## Vercel Login

### **Prerequisite**

1. Make sure you have access to this [Vault item](https://vault.scottylabs.org/#/vault?itemId=9cc883d0-1eb7-45cf-b245-b2c10e07cb3e&action=view).
2. Make sure you are in this [Google Group](https://groups.google.com/a/andrew.cmu.edu/g/sl-ops/members).

### **Steps**

1. Navigate to https://vercel.com. Press “Log In”.
2. Use the email in the Vault (prerequisite 1).
3. Check forwarded email (prerequisite 2) for the Vercel Login code. 
4. Use the TOTP in the Vault (prerequisite 1).

## Railway Login

### **Prerequisite**

1. Make sure you have access to this [Vault item](https://vault.scottylabs.org/#/vault?itemId=61659dc1-267e-4fa9-ae2b-1c12e5987023&action=view).
2. Make sure you are in this [Google Group](https://groups.google.com/a/andrew.cmu.edu/g/sl-ops/members).

### **Steps**

1. Navigate to https://railway.com. Press “Sign In” and use “Log in using email”.
2. Use the email in the Vault (prerequisite 1).
3. Check forwarded email (prerequisite 2) for the Railway Login code. 
4. Use the TOTP in the Vault (prerequisite 1).

## DB Migration

SSH into Railway server and run 

```
bun i drizzle-kit drizzle-orm pg 
bun x drizzle-kit migrate
```