# Group Policy Configuration: Password and Account Lockout Policy

This section demonstrates how **Group Policy Management** was used to configure **password policies** and **account lockout policies** within an Active Directory domain to enhance security and enforce best practices.

---

## Step-by-Step Implementation

### Step 1: Open Group Policy Management
- Opened **Server Manager**
- Navigated to **Tools → Group Policy Management**

<img src="https://imgur.com/IWW4oRv.png" height="70%" width="70%"/>

---

### Step 2: Edit Default Domain Policy
- Expanded the domain: **minsithu.com**
- Navigated to **Group Policy Objects**
- Right-clicked **Default Domain Policy**
- Selected **Edit**

<img src="https://imgur.com/ZJuOVm5.png" height="70%" width="70%"/>

---

### Step 3: Navigate to Password Policy Settings
- In Group Policy Management Editor, navigated to:
  - **Computer Configuration → Policies → Windows Settings**
  - **Security Settings → Account Policies → Password Policy**

<img src="https://imgur.com/1LTeFF9.png" height="70%" width="70%"/>

---

### Step 4: Configure Maximum Password Age
- Modified **Maximum password age**
- Set value to **90 days**

<img src="https://imgur.com/GVIlMdM.png" height="70%" width="70%"/>

---

### Step 5: Configure Minimum Password Length
- Modified **Minimum password length**
- Set value to **12 characters**

<img src="https://imgur.com/OTB0cYy.png" height="70%" width="70%"/>

---

### Step 6: Configure Account Lockout Threshold
- Navigated to **Account Lockout Policy**
- Modified **Account lockout threshold**
- Set value to **3 invalid logon attempts**

<img src="https://imgur.com/dMP3KNo.png" height="70%" width="70%"/>

---

### Step 7: Configure Account Lockout Duration
- Modified **Account lockout duration**
- Set value to **360 minutes**

<img src="https://imgur.com/tWapOW6.png" height="70%" width="70%"/>

---

### Step 8: Review Resultant Policy Settings
- Reviewed the updated password and account lockout policy settings
- Confirmed all changes were applied successfully

<img src="https://imgur.com/4u8ngRb.png" height="70%" width="70%"/>

---

### Step 9: Test Account Lockout Policy
- Logged in as a domain user
- Entered incorrect password **3 times**
- Account was automatically locked as per policy

<img src="https://imgur.com/5mRiRTk.png" height="70%" width="70%"/>

---

### Step 10: Unlock User Account
- Opened **Active Directory Users and Computers**
- Located the locked user account
- Navigated to **Account** tab
- Checked **Unlock account**
- Applied the changes

<img src="https://imgur.com/Et7USrZ.png" height="70%" width="70%"/>

---

### Step 11: Verify Account Unlock
- Confirmed the user account was successfully unlocked
- User was able to log in normally after unlock

<img src="https://imgur.com/02YagJQ.png" height="70%" width="70%"/>

---
