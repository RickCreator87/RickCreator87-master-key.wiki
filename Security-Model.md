
# 📘 Page 5 — Security Model

## Security Model

The Master Key app follows GitHub’s recommended security posture:

1. Cryptographic Authentication
- JWTs signed with your private key  
- Short‑lived installation tokens  

2. Webhook Verification
- HMAC SHA‑256 signature validation  

3. Principle of Least Privilege
- Only required permissions are granted  

4. No Long‑Lived Secrets
- Tokens expire automatically  
- No OAuth tokens stored  

5. Full Auditability
- Every action is logged  
- GitHub provides built‑in audit trails  

