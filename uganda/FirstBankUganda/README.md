# First Bank Uganda - Account Opening Application

## Setup, Compilation, and Operation Guide

### Prerequisites

| Requirement | Version | Purpose |
|-------------|---------|---------|
| Java JDK | 17 or higher | Runtime and compilation |
| Apache Maven | 3.8+ | Build automation |
| MS Access (Optional) | 2016+ | To open/inspect the database file |

### Project Structure

```
FirstBankUganda/
├── pom.xml                          # Maven build configuration
├── README.md                        # This documentation
├── data/                            # Database files (created at runtime or pre-existing)
│   └── FirstBankUganda.accdb        # MS Access database file
└── src/
    └── main/
        ├── java/com/firstbank/uganda/
        │   ├── AccountOpeningApp.java           # Main JavaFX application
        │   ├── model/
        │   │   ├── Account.java                 # Abstract base class
        │   │   ├── AccountFactory.java          # Polymorphic factory
        │   │   ├── Branch.java                  # Branch enumeration
        │   │   ├── SavingsAccount.java          # Concrete account types
        │   │   ├── CurrentAccount.java
        │   │   ├── FixedDepositAccount.java
        │   │   ├── StudentAccount.java
        │   │   └── JointAccount.java
        │   ├── validation/
        │   │   ├── Validator.java               # Field validation engine
        │   │   └── ValidationResult.java        # Validation result holder
        │   ├── dao/
        │   │   └── DatabaseManager.java         # Database persistence
        │   └── util/
        │       └── AccountNumberGenerator.java  # Account number sequencing
        └── resources/
            └── styles.css                     # Application styling
```

### Compilation Instructions

**Step 1: Clone or extract the project**
```bash
cd /path/to/FirstBankUganda
```

**Step 2: Compile with Maven**
```bash
mvn clean compile
```

**Step 3: Run the application**
```bash
mvn javafx:run
```

**Alternative: Create executable JAR**
```bash
mvn clean package
java -jar target/account-opening-app-1.0-SNAPSHOT.jar
```

### MS Access Database Persistence

The application is pre-configured to persist new bank accounts to a Microsoft Access database (`.accdb` format). 

1. **UCanAccess Driver Integration**: 
   We use the pure-Java **UCanAccess** JDBC driver. This means MS Access does **not** need to be installed on your machine to compile or run the application (ideal for Mac and Linux environments).

2. **Automated Schema Creation**:
   On first launch, if the database file `data/FirstBankUganda.accdb` does not exist, the application will automatically create a new blank Access database and build the necessary `accounts` and `account_counters` tables dynamically.

### Operation Instructions

#### Creating a New Account

1. **Launch the application** - The main window appears with bank branding

2. **Fill Personal Information**:
   - First Name: Letters only, 2-30 characters (e.g., "Allan")
   - Last Name: Letters only, 2-30 characters (e.g., "Okello")
   - NIN: Exactly 14 alphanumeric characters, UPPERCASE (e.g., "CM9405210ABCDE")

3. **Enter Contact Details**:
   - Email: Valid format, must match confirmation
   - Phone: Must start with +256 followed by 9 digits

4. **Set Security PIN**:
   - 4-6 digits, cannot be all identical (e.g., "1234" valid, "0000" invalid)
   - Must match confirmation

5. **Select Date of Birth**:
   - Year, Month, Day dropdowns with automatic day adjustment
   - Leap years handled correctly (February 29 available in leap years)
   - Age calculated and displayed automatically

6. **Choose Account Details**:
   - Account Type determines minimum deposit:
     | Type | Minimum | Special Rules |
     |------|---------|---------------|
     | Savings | UGX 50,000 | Earns interest, no overdraft |
     | Current | UGX 200,000 | Overdraft allowed, no interest |
     | Fixed Deposit | UGX 1,000,000 | Locked term, highest interest |
     | Student | UGX 10,000 | Age must be 18-25 |
     | Joint | UGX 100,000 | Requires second NIN |

   - Branch selection generates account number prefix (KLA, GUL, etc.)

7. **Click Submit** - Validation runs with inline errors or success

#### Validation Behavior

- **Inline errors** appear in red next to offending fields
- **Summary dialog** lists all errors if validation fails
- **Green success** display shows formatted account record

#### Sample Valid Record

```
ACC: KLA-2026-000142 | Okello Allan | Savings | Kampala | DOB 2004-02-29 | 
+256772123456 | Deposit 50,000 | okello.allan@firstbank.co.ug
```

### Troubleshooting

| Issue | Solution |
|-------|----------|
| JavaFX not found | Ensure JavaFX SDK is installed or use Maven |
| Database locked | Close other instances; delete `.lock.db` files |
| Invalid NIN format | Use exactly 14 uppercase alphanumeric characters |
| Age validation fails | Check DOB and account type compatibility |
| Deposit too low | Verify account type minimum requirements |

### Design Decisions

The application was built with JavaFX instead of Swing for a more modern, professional appearance that aligns with banking standards. UCanAccess is integrated to provide cross-platform Microsoft Access database persistence directly in Java without native external dependencies. The polymorphic account type hierarchy allows new products and rules to be added without modifying validation logic - simply create a new subclass and register it in the factory.

### Version History

- **v1.0** (2026-06-22) - Initial release with all required features

---

*First Bank Uganda - Development Team*
