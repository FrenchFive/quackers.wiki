Temporary Fix
```bash
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
```

Long term Fix
```bash
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
```