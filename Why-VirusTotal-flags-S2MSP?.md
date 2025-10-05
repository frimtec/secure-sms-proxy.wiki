## Understanding the 🛡️VirusTotal Flags

Since September 2025, [🛡️VirusTotal](https://www.virustotal.com) reports for S2MSP releases (e.g., [[release 3.5.5](https://www.virustotal.com/gui/file/e21b40a5daed7d60667d381e74f8c40f1f0e31e39ed2c0bd17611391ed53ec82/detection/f-e21b40a5daed7d60667d381e74f8c40f1f0e31e39ed2c0bd17611391ed53ec82-1759082541)](https://www.virustotal.com/gui/file/e21b40a5daed7d60667d381e74f8c40f1f0e31e39ed2c0bd17611391ed53ec82/detection/f-e21b40a5daed7d60667d381e74f8c40f1f0e31e39ed2c0bd17611391ed53ec82-1759082541)) have shown a low rate of detection, specifically **3 out of 67** scanners flagging the file as potentially malicious. This is known as a **'false positive'**.

---

## Why These Flags Occur (False Positives)

The detections are due to the **SMS permissions** that S2MSP requires for its core functionality as an SMS proxy.

* **AhnLab-V3** and **Ikarus** both specifically flag the software based on its SMS-related permissions, classifying it as **PUP/Android.SMSAgent.1309219** and **Trojan-SMS.AndroidOS.FakeInst**, respectively. These generic labels are triggered by the legitimate use of SMS functions within our app.

* **Google** provides an unspecific **"Detected"** warning. Given that the other detailed warnings point directly to the SMS permissions, we strongly **suppose** that Google's flag is also related to the necessary SMS capabilities of the application.

---

## The Verdict: Not an Issue

The flagged permissions are **essential** for S2MSP to perform its function as an SMS proxy. The scanners are misinterpreting our application's legitimate, required access to SMS features as potentially malicious behavior because it mirrors the *type* of permissions requested by true SMS malware. This is a common occurrence with tools that perform core operating system functions like sending or receiving SMS.

In summary, the low detection rate is a **false alarm** triggered by the application's required SMS permissions, and the S2MSP software is **safe to use**.