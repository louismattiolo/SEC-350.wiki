Objective

The purpose of this lab is to ensure that system logs across multiple devices consistently record time information, including timezone and year. This standardization is crucial for accurate event correlation and forensic analysis.



***
1. RW01: Updating rsyslog Configuration

Observed that the logs do not include timezone information.

Located the rsyslog.conf file and commented out the relevant line to enable high-precision timestamps.
![image](https://github.com/user-attachments/assets/d8d906c7-67ca-4897-a80f-df69cd80c533)

Restarted rsyslog to apply changes.

Verified logs now include timezone/offset information.
![image](https://github.com/user-attachments/assets/0bd43035-3988-439c-aa92-8924e4a83a0e)
