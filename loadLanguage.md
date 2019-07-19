# loadLanguage
**Returns:** Nothing
## Description
Checks the browser language, and sees if there's any available language that matches with it.
## Arguments
### prefix
If you have set any prefix on the language file, before the language code. For example `login-en-US.json` for the login page, you should run `loadLanguage("login-")`
### suffix
If you have set any suffix on the language file, after the language code. For example `en-US-login.json` for the login page, you should run `loadLanguage("", "-login")`