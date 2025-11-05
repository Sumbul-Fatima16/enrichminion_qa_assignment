Bug Report – EnrichMinion App



**Prepared by**: Sumbul Fatima  

**Date:** 2025-11-03  

**Application URL:** \[https://enrichminion.vercel.app](https://enrichminion.vercel.app)  

**Test Data Used:** `Test\_File.csv`  







\## Summary

Comprehensive manual testing was performed for the following modules:



\- Signup  

\- Login / Logout  

\- Enrichment (CSV-based data enrichment)  

\- Verification (Email validation)



A total of **5 bugs/observations** were logged during testing — 2 major, 2 minor, and 1 enhancement.  

Each issue is analyzed for its **Root Cause (Frontend / Backend)** based on DevTools and UI behavior.



---



**BUG\_01 – Signup allows registration with weak or short password**



**Severity:** Major  

**Priority:** High  

**Module:** Signup  



**Steps to Reproduce:**

1\. Navigate to the Signup page.  

2\. Enter valid name and email.  

3\. Enter password as `12345`.  

4\. Click “Sign Up”.



**Expected Result:**

App should reject weak passwords and show “Password must be at least 8 characters” or “Use a strong password” message.



**Actual Result:**  

Signup succeeds and user is redirected to login page without any warning.



**Evidence:https:**//github.com/YOURUSERNAME/enrichminion\_qa\_assignment/blob/main/evidence/bug01\_signup\_invalid\_email.png

Observed in UI; network tab shows success response for signup with weak password.  



**Root Cause Analysis (RCA):** 

\- **Frontend:** Missing password strength validation before submission.  

\- **Backend:** No password strength enforcement in API.



**Suggested Fix:** 

\- Add frontend regex to check password complexity.  

\- Enforce backend rule for minimum length and mixed characters.



---



**BUG\_02 – Login accepts invalid email format and calls API**



**Severity:** Medium  

**Priority:** Medium  

**Module:** Login  



**Steps to Reproduce:**

1\. Open Login page.  

2\. Enter email as `abc@xyz` (invalid format).  

3\. Enter a valid password.  

4\. Click “Login”.



**Expected Resul**t:  

Frontend should prevent submission and show inline error “Invalid email format.”



**Actual Result:**

Request is sent to API, which returns 400 Bad Request — no client-side validation error shown.



**Evidence:** https://github.com/SumbulFatima-16/enrichminion\_qa\_assignment/blob/main/evidence/bug02\_login\_valid\_fail.png

Network request observed to `/api/login` with malformed email.  



**RCA:**  

\- **Frontend:** Missing input validation for email pattern before API call.  

\- **Backend:** Correctly rejects invalid email.



**Suggested Fix:**

Add frontend validation using standard email regex.



---



**BUG\_03 – Enrichment module processes invalid LinkedIn URL from CSV**



**Severity:** Major  

**Priority:** High  

**Module:** Enrichment  



**Steps to Reproduce:**

1\. Login successfully.  

2\. Go to Enrichment module.  

3\. Upload `Test\_File.csv` containing one record with LinkedIn as `linkedin.com/in/username` (no https://).  

4\. Click “Start Enrichment”.



**Expected Result:** 

Invalid LinkedIn URL should be flagged as an error in the results table or ignored with message “Invalid URL format.”



**Actual Result:** 

Row processed as valid with no warnings; API response shows `"status": "success"` for all records.



**Evidence:**  https://github.com/SumbulFatima-16/enrichminion\_qa\_assignment/blob/main/evidence/bug03\_enrichment\_freeze.png

\- CSV test file used: `Test\_File.csv`  

\- Network response JSON:  

&nbsp; ```json

&nbsp; { "status": "success", "processed": 1, "errors": \[] }





---



**BUG\_04 – Verification API returns unclear error message for invalid emails**



**Severity**: Minor

**Priority:** Medium

**Module:** Email Verification



**Steps to Reproduce:**

1\.Navigate to the Verification module.

2\.Enter test@xyz (invalid format).

3\.Click “Verify”.



**Expected Result:**

Should return message: “Invalid email format.”



**Actual Result:**

Response: { "valid": false } — no message or reason provided.



**Evidence:** https://github.com/SumbulFatima-16/enrichminion\_qa\_assignment/blob/main/evidence/bug04\_verification\_500.png

Network tab → Response body: { "valid": false }



**RCA:**

Backend: API lacks descriptive message field for invalid input.

Frontend: Displays plain result, no context.



**Suggested Fix:**

Add message field in API response (e.g., "message": "Invalid email format").



---



**BUG\_05 – No loading indicator during enrichment operation**



**Severity:** Minor

**Priority:** Low

**Module:** Enrichment



**Steps to Reproduce:**

1\.Upload CSV file with multiple rows.

2\.Click “Start Enrichment.”

3\.Observe UI until result appears.



**Expected Result:**

App should show a loader or progress bar during processing.



**Actual Result:**

UI remains static; user may think it’s unresponsive until results appear.



**Evidence:** https://github.com/SumbulFatima-16/enrichminion\_qa\_assignment/blob/main/evidence/bug04\_verification\_500.png

Observed during enrichment of 10+ records. No spinner or visual cue.



**RCA:**

Frontend: Missing loading state handling.



**Suggested Fix:**

Implement loading spinner or progress bar for better UX.





