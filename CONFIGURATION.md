
# 📘 Page 4 — Configuration

## Configuration

### Private Key
- Stored securely  
- Loaded at runtime  
- Used to generate JWTs  

### Webhook Secret
- Validates incoming GitHub events  
- Prevents spoofed requests  

### Permissions
- Must match the app’s operational scope  
- Over‑permissioning is rejected  

### Event Subscriptions
Common events:
- push
- pull_request
- issues
- installation
- installation_repositories
