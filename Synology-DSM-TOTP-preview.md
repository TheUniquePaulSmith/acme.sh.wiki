> **Preview only.** Proposed update to section 20 of the acme.sh [deployhooks wiki page](https://github.com/acmesh-official/acme.sh/wiki/deployhooks#20-deploy-the-certificate-to-synology-dsm), for [PR #7375](https://github.com/acmesh-official/acme.sh/pull/7375) (native `SYNO_TOTP_SECRET` support). It will be applied to the real wiki after the PR is merged. This page's history shows the exact change.

## 20. Deploy the certificate to Synology DSM

As pointed out [inside the deploy script file](https://github.com/acmesh-official/acme.sh/blob/ff090d2f74f994da4bca89b942b08bb714b25a46/deploy/synology_dsm.sh#L11-L38) itself, only 3 simple steps are required for deploy:
1. Set the required environment variables which used for authentication while deploying:
   - (Recommend) Use an automatically created temp admin user by executing `export SYNO_USE_TEMP_ADMIN=1`.
     In this way, you won't need to provide any admin credentials, the deploy script itself will utilize Synology built-in utils to complete authentication, so it designed to only support locally deployment, and can't be used to deploy in docker or deploy remotely.

     After deploy script exits, the temp admin user should either not have been created or has already been deleted, however it may still remain if script exits unexpectedly (e.g., aborted by pressing "Ctrl+C"), in this case, you can safely delete it via "Control Panel".

   - Use your existing admin user by provide its credential (username, password, OTP):
     1. Execute `export SYNO_USERNAME="adminUser"` where `adminUser` is any user with sufficient administrative rights, e. g. `admin`.
     2. Execute `export SYNO_PASSWORD="adminPassword"` where `adminPassword` is the chosen user's password.

     Tip: to limit exposure, you can create a dedicated user that is a member of the `administrators` group but has every other permission/application set to "Deny" -- certificate deployment still works, while the user cannot log in to DSM apps.

     Script will load previous saved conf for subsequent deployments, so if you used to use temp admin method and want to change to deploy with existing admin user, you need to execute `export CLEAR_SYNO_USE_TEMP_ADMIN=1` first.

2. Set optional environment variables, if you won't need to change the defaults, then just skip this step, all optional exports are as the following (shown values are the examples):
   - common optional variables
     ```
     - export SYNO_SCHEME="http"         - defaults to "http"
     - export SYNO_HOSTNAME="localhost"  - defaults to "localhost"
     - export SYNO_PORT="5000"           - defaults to "5000"
     - export SYNO_CREATE=1 - to allow creating the cert if it doesn't exist
     - export SYNO_CERTIFICATE="" - to replace a specific cert by its description
     ```
   - temp admin 2FA-OTP optional variables
     ```
     - export SYNO_LOCAL_HOSTNAME=1   - if set to 1, force to treat hostname is
                                        targeting current local machine (since
                                        this method only locally supported)
     ```
   - existing admin 2FA-OTP optional variables
     ```
     - export SYNO_OTP_CODE="XXXXXX" - if set, script won't require to
                                       interactive input the OTP code
     - export SYNO_DEVICE_NAME="CertRenewal" - if set, script won't require to
                                               interactive input the device name
     - export SYNO_DEVICE_ID=""      - (deprecated, auth with OTP code instead)
                                       required for omitting 2FA-OTP
     - export SYNO_TOTP_SECRET="BASE32SECRET" - the account's 2FA-OTP secret
                                       key (shown when enrolling 2FA in DSM as
                                       "enter key manually"). If set, a fresh
                                       OTP code is generated on every deploy,
                                       so unattended renewals keep working
                                       without relying on SYNO_DEVICE_ID.
                                       Saved to the domain conf: protect it as
                                       you would SYNO_PASSWORD.
     ```

3. Execute the command `acme.sh --deploy --deploy-hook synology_dsm -d example.com` to deploy the certificate for `example.com` to your DSM.


### About the authentication

> If you installed `acme.sh` in DSM rather than docker, and executed `export SYNO_USE_TEMP_ADMIN=1`, feel free to skip this section, because we won't need your own credential at all. BTW, if your DSM lost the required built-in tools to create temp admin user, the script will let you know, so you can back here to learn more.
>
> We highly recommand you to choose the temp user method if avaiable, so you won't need to provide any of your own DSM credential, and the script won't need to store related credential (in plaintext) on your disk.

For accessing the DSM successfully, the script will require you to provide your admin user credential (username & password), you can do it by exporting them, and for the future automatic execution, the script will save them in your disk (in plaintext).

In recent DSM versions, Synology requires 2-factor authentication enabled for admin users, and requires a TOTP (Time-based One Time Password) code for API-based logins. The script supports two ways to handle this.

**Device ID (default).** The script asks for the TOTP code of the admin user (defined by `SYNO_USERNAME`) only once, plus a device name for verification (`CertRenewal` by default). It then obtains the "device ID" and stores it (in plaintext) in your local configuration file, so subsequent deployments can skip the TOTP code. If you don't want to input the info interactively, execute `export SYNO_OTP_CODE="XXXXXX"` and `export SYNO_DEVICE_NAME="CertRenewal"` beforehand.

In early versions of the deployment script, users had to get the device ID manually: it's the `did` cookie value stored in the browser, usually read via devtools, then set with `export SYNO_DEVICE_ID="<device_id>"`. This still works but is deprecated.

**TOTP secret.** If you execute `export SYNO_TOTP_SECRET="<base32 secret>"` (the key DSM shows when you choose to enter the key manually while enrolling 2FA), the script generates a fresh TOTP code itself on every deploy. It uses only `openssl`, which acme.sh already requires, so `oathtool` or any other extra tool is no longer needed. In this mode no device ID is requested or stored, any saved `SYNO_DEVICE_ID` is ignored, and `SYNO_DEVICE_NAME` defaults to `CertRenewal`, so the deploy runs without any prompts.

Keep in mind that the TOTP secret *is* the second factor: it is saved (base64-encoded, not encrypted) in your domain configuration file next to the password, so anyone who can read that file can log in as that admin user. Protect it as you would `SYNO_PASSWORD`, and consider using a dedicated admin account. To stop using it, execute `export CLEAR_SYNO_TOTP_SECRET=1` before the next deploy.

### Additional optional parameters

It's recommended to set `SYNO_SCHEME` to `https`, `SYNO_PORT` to `5001` and `SYNO_HOSTNAME` to your actual DSM's domain (e.g., `nas.example.com`)  instead of the defaults. Which increased security by TLS-based connection.

However, using `https` & `localhost` may require addition of the [`--insecure` command line argument](https://github.com/acmesh-official/acme.sh/wiki/Options-and-Params) to successfully deploy the certificate to DSM:
```sh
acme.sh --deploy --insecure --deploy-hook synology_dsm -d example.com
```

Though, enabling HTTP/2 still might give you a `curl 16 error` warning, although the script succeeded anyways.

Additionally, if you choose to use temp admin user method, and to prevent confusion, the value of `SYNO_HOSTNAME` must targets to current local machine (e.g., `localhost` or `127.0.0.1`), however if your custom SYNO_HOSTNAME does indeed target to current local machine, you can execute `export SYNO_LOCAL_HOSTNAME=1` to explicitly declare it before deploying.


When issuing a certificate (e.g., Let's Encrypt) for the first time instead of renewing it, `export SYNO_CREATE=1` must be executed once.
Any subsequent run won't need that variable, hence it's not saved within your configuration file at all.


`SYNO_CERTIFICATE` is set as empty string by default, so the script will replace "default synology certificate" by your domain certificate, it should be all fine. however if you don't want to do so, you can always change it's value to anything you want to describe the certificate.
The deployed certificate should show up inside `Control Panel` -> `Security` -> `Certificates`, it can be assigned to specific services (or set as the default certificate).

