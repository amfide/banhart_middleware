# banhart_middleware
# Banhart LabLink

**Laboratory Middleware System for Automated FBC Result Entry**

A Python-based middleware solution that automates the transfer of Full Blood Count (FBC) results from a Rayto RT-7600S analyzer to a legacy Hospital Management System (HMS) via HL7 messaging and GUI automation.

---

## 🏥 Overview

Banhart LabLink eliminates manual data entry by:
1. **Receiving** HL7 ORU^R01 messages from the Rayto analyzer via TCP/IP
2. **Parsing** patient demographics and 20 FBC parameters
3. **Displaying** results in a user-friendly review interface
4. **Automating** data entry into the HMS with strict safety validation

### Key Features

- ✅ **HL7 TCP Listener** - Receives real-time results from analyzer
- ✅ **Smart Parsing** - Extracts patient info and test results
- ✅ **Safety Validation** - Verifies patient demographics before data entry
- ✅ **GUI Automation** - Uses pywinauto for HMS interaction
- ✅ **Search & Filter** - Find patients by name, sex, date, or status
- ✅ **Status Indicator** - Real-time connection monitoring
- ✅ **History Tracking** - View all pending and pushed results

---

## 📋 Requirements

### Software
- **Python 3.11+**
- **Windows OS** (for pywinauto automation)
- **Rayto RT-7600S Analyzer** (or compatible HL7 source)
- **VB HMS Application** (target system)

### Python Dependencies
```
PyQt6
pywinauto
```

---

## 🚀 Quick Start

### 1. Installation

```powershell
# Clone the repository
git clone https://github.com/amfide/banhart-lablink.git
cd banhart-lablink

# Create virtual environment
python -m venv venv

# Activate virtual environment
venv\Scripts\activate

# Install dependencies
pip install PyQt6 pywinauto
```

### 2. Configuration

**Analyzer Setup:**
- Configure Rayto RT-7600S to send HL7 messages
- Set destination IP to this computer's IP address
- Set port to **6000**
- Protocol: **HL7 over TCP/IP**

**HMS Setup:**
- Ensure VB HMS is installed and accessible
- Note the window title pattern (e.g., "Patient Record - ...")

### 3. Running the Application

**Production Mode:**
```powershell
# Double-click START_LABLINK.bat
# OR
python lab_link_app.py
```

**Testing Mode (without analyzer):**
```powershell
# Terminal 1: Start the application
python lab_link_app.py

# Terminal 2: Send test data
python test_packet_sender.py
```

---

## 📁 Project Structure

```
banhart_lablink/
├── lab_link_app.py          # Main application launcher
├── ui.py                     # PyQt6 user interface
├── automation.py             # HMS automation logic
├── hl7_listener.py           # TCP listener for HL7 messages
├── rayto_parser.py           # HL7 message parser
├── database.py               # SQLite database operations
├── lab_middleware.db         # Patient records database
├── START_LABLINK.bat         # One-click launcher
├── test_packet_sender.py     # Testing tool (simulates analyzer)
├── inspect_vb_hms.py         # HMS diagnostic tool
├── dummy_hms.py              # Testing HMS simulator
├── USER_GUIDE.md             # End-user documentation
└── README.md                 # This file
```

---

## 🔧 HMS Integration

### First-Time Setup

1. **Inspect the HMS:**
   ```powershell
   python inspect_vb_hms.py
   ```
   This will show you the control types and field positions.

2. **Update automation.py:**
   
   **Line 106** - Change control type:
   ```python
   if cls == "Edit":  # For VB HMS (standard Windows controls)
   # OR
   if cls == "TkChild":  # For Tkinter-based HMS
   ```
   
   **Line 123** - Adjust START_INDEX:
   ```python
   START_INDEX = X  # Number from inspector output
   ```

3. **Test with dummy data:**
   - Run `test_packet_sender.py`
   - Click "Push to HMS"
   - Verify fields are filled correctly

---

## 🎯 Usage Workflow

### Daily Operation

1. **Start Application**
   - Double-click `START_LABLINK.bat`
   - Verify green status: "● HL7 Listener: Connected (Port 6000)"

2. **Automatic Reception**
   - Analyzer sends results → Appears in "Pending Patients"
   - No manual intervention needed

3. **Review & Push**
   - Click patient name to view results
   - Verify demographics and test values
   - Click "Push to HMS"
   - System validates patient match
   - Results auto-fill in HMS

4. **Manual Save**
   - Review filled data in HMS
   - Click "Save" in HMS to finalize

### Safety Features

**Demographics Validation:**
- System compares patient Name, Sex, and Age
- HMS window title must contain matching demographics
- Push aborts if mismatch detected
- Detailed error message shows what didn't match

**Visual Confirmation:**
- HMS window must be visible on screen
- All fields must be accessible
- User reviews before final save

---

## 🧪 Testing

### Test Without Analyzer

```powershell
# Start the application
python lab_link_app.py

# In another terminal, send test data
python test_packet_sender.py
```

**Expected Result:**
- "MUSTAPHA ABDUL RAHMAN" appears in pending list
- Click to view 20 FBC parameters
- Push to HMS (if HMS is open)

### Test HMS Automation

```powershell
# Start dummy HMS for testing
python dummy_hms.py

# Start application
python lab_link_app.py

# Send test data
python test_packet_sender.py

# Push and verify
```

---

## 🛠️ Troubleshooting

### Listener Not Connected
- **Check:** Firewall settings (allow port 6000)
- **Check:** No other application using port 6000
- **Fix:** Restart application

### No Patients Appearing
- **Check:** Analyzer configuration (IP and port)
- **Check:** Network connectivity
- **Test:** Run `test_packet_sender.py` to verify listener works

### Push to HMS Failed
- **Check:** HMS window is open and visible
- **Check:** Patient demographics match exactly
- **Check:** All HMS fields are visible (not scrolled off-screen)
- **Run:** `inspect_vb_hms.py` to verify control detection

### Wrong Fields Being Filled
- **Run:** `inspect_vb_hms.py` to see field positions
- **Adjust:** START_INDEX in `automation.py` (line 123)
- **Test:** Push again and verify

---

## 📊 Database Schema

### Patients Table
- `id` - Auto-increment primary key
- `lab_number` - Unique lab identifier
- `name` - Patient full name
- `sex` - M/F
- `age` - Patient age
- `created_at` - Timestamp
- `status` - PENDING/PUSHED

### Results Table
- `id` - Auto-increment primary key
- `patient_id` - Foreign key to patients
- `test_code` - Parameter name (WBC, RBC, etc.)
- `value` - Test result value
- `unit` - Measurement unit
- `flag` - Abnormal flag (H/L/N)

---

## 🔐 Security Considerations

- **Local Network Only** - Listener binds to all interfaces (0.0.0.0)
- **No Authentication** - Assumes trusted network environment
- **Database** - SQLite stored locally (no encryption)
- **Validation** - Demographics check prevents wrong-patient errors

**Recommendations:**
- Run on isolated lab network
- Restrict port 6000 to analyzer IP only
- Regular database backups
- Audit pushed results periodically

---

## 📝 License

This project is proprietary software developed for Banhart Specialist Hospital.

---

## 👥 Support

**Technical Issues:**
- Check `USER_GUIDE.md` for detailed instructions
- Run diagnostic tools (`inspect_vb_hms.py`, `check_db.py`)
- Review terminal output for error messages

**Contact:**
- Hospital IT Department
- Rayto Technical Support (analyzer issues)

---

## 🚧 Known Limitations

- **Windows Only** - pywinauto requires Windows OS
- **Single HMS Instance** - Targets one HMS window at a time
- **Manual Save Required** - User must click Save in HMS
- **Visible Window Required** - HMS fields must be on-screen
- **No HL7 ACK** - Does not send acknowledgment messages

---

## 🔄 Future Enhancements

- [ ] HL7 ACK response implementation
- [ ] Multi-analyzer support
- [ ] Chemistry module integration
- [ ] Automated HMS save (if safe)
- [ ] Network configuration UI
- [ ] Result printing capability
- [ ] Audit log export

---

## 📚 Additional Documentation

- **USER_GUIDE.md** - Detailed user instructions
- **Database Schema** - See `database.py`
- **HL7 Message Format** - See `rayto_parser.py`
- **Automation Logic** - See `automation.py`

---

## 🙏 Acknowledgments

- **Rayto Electronics** - RT-7600S analyzer
- **PyQt6** - User interface framework
- **pywinauto** - Windows automation library

---

**Version:** 1.0.0  
**Last Updated:** December 2025  
**Developed for:** Banhart Specialist Hospital Laboratory
