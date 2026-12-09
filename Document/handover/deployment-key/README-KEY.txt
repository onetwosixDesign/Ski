DEPLOYMENT KEY - SECRET

deployment.key   : 32-byte HMAC-SHA256 key that signs all Ski Tester firmware.
deployment-key.h : the same key as a C header (built into the daughter bootloader).

- Store in a password manager / secrets vault plus one offline encrypted backup.
- For builds, copy both files into the git-ignored private folder of each firmware project.
- Never commit to GitHub, paste into a chat or e-mail unencrypted.
- Delete this copy once it is stored safely.
