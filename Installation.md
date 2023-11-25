To get started, download the latest release and upload to your server.

Next, need to rename .env.example to .env then make change the following to match your needs:

The main things to edit will be:

 - `APP_URL`
 - All `DB_*` values
 - `API_BASE_URI`
 - All `OP_*` values
 - All `DISCORD_*` values
 - `STEAM_API_KEY`

```
APP_NAME="GTA RP Business CRM"
APP_ENV=local
LIVEWIRE_ENV=production
APP_KEY=
APP_DEBUG=false
APP_URL=https://mysite.com

LOG_CHANNEL=stack
LOG_LEVEL=debug

DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=
DB_USERNAME=
DB_PASSWORD=

# Set to either Fire on Database
SESSION_DRIVER=file
SESSION_LIFETIME=14400

# Live Data API from your FiveM Server (Currently Only Designed For OPFramework Based Servers)
API_BASE_URI=

# OPFW API Key Eg. https://rest.opfw.net/c3
OP_FW_REST_URI=

OP_FW_API_KEY=


# Discord Client ID and OAuth Secret
DISCORD_CLIENT_ID=
DISCORD_SECRET=

# Discord Bot Token
DISCORD_TOKEN=

# Steam API key: https://steamcommunity.com/dev/apikey
STEAM_API_KEY=

```

Save the file, then run the following command

```
php artisan key:generate
```

This will set you APP_KEY value

Next you need to setup the DB Schema

To do this run 
```
php artisan migrate
```

This will create your DB structure.

Finally you will need to create your Admin user.

To do this you first need to get a password hash using the following command (change `password` with what you want your password to be)

```
php artisan tinker;
>>> echo Hash::make('password');
$2y$10$pPbZ6SkVvlvUGRimBincTet7LunTW/aDQA849gZrG5yAtBop7c5w2⏎
>>>
``` 
Copy the hash, then you can press Ctrl + C to exit Artisan Tinker.

Now run the following SQL Insert Command (Replacing the values with your values)

 - Replace `Firstname` with your characters first name (2 Places to do this)
 - Replace `Lastname` with your characters first name (2 Places to do this)
 - Replace `123-4567` with your characters Cell Phone Number
 - Replace `Generated Password Here` with the generated hash from the previous step
 - Replace `Your CID` with your characters CID
 - Replace `Your Steam FiveM ID` with your Steam FiveM ID, it should start with `steam:` (Optional) 

```
INSERT INTO `users`(`name`, `email`, `cell`, `towID`, `email_verified_at`, `password`, `remember_token`, `created_at`, `updated_at`, `onDuty`, `cid`, `steamId`, `IsAdmin`, `disabled`)
VALUES ('Firstname Lastname','Firstname.Lastnane','123-4567',null,CURRENT_TIMESTAMP(),'Generated Password Here',NULL,CURRENT_TIMESTAMP(),CURRENT_TIMESTAMP(),0,'Your CID','Your Steam FiveM ID',1,0)
```
With that you will be able to log into the control panel and should see the Admin section where you can add new users!

It is also advised to change the session driver from `file` to `database` in the `.env` file after first install