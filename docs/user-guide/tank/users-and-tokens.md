# Users and API tokens

Tank has two kinds of credential, for two kinds of client:

| | For | Signs in with |
| --- | --- | --- |
| **Users** | People using the web interface | A username and password |
| **API tokens** | Scripts and automation | A token sent with each request |

Everything in Tank except the sign-in page requires one or the other.

## Users

The **Users** page lists the accounts on the board and lets you add accounts, change
passwords and delete accounts.

A new board has one account, `admin`, with the password `openjbod`.

### Limits

| | |
| --- | --- |
| Accounts | Up to 5 |
| Username | 1 to 31 characters, unique and case-sensitive |
| Password | 8 to 64 characters |

All accounts have the same access. There are no roles or read-only users.

Passwords are stored only as a salted hash, never as plain text, so a forgotten
password cannot be read back, only replaced.

### Changing a password

1. Under **Change User Password**, choose the account from **Select User**.
2. Enter the new password twice.
3. Click **Change Password**.

Do this for `admin` as soon as you first sign in.

### Adding a user

1. Under **Add New User**, enter a username and enter the password twice.
2. Click **Add User**.

Giving each person their own account means you can remove one person's access later
without changing a password everyone shares.

### Deleting a user

Click the delete control next to the account in **Current Users** and confirm.
Deletion cannot be undone.

!!! info "If no accounts exist"
    Tank will not run with no users. If it starts and finds none, it creates the
    default `admin` account again, with the default password.

### If you are locked out

If nobody can sign in, there is no password recovery. Erase the flash and flash again
to return to the default account, as described in
[Starting from scratch](../board/reflashing.md#starting-from-scratch). If you kept a
[settings backup](firmware-and-reset.md#backup-and-restore), restore it afterwards.

## API tokens

An API token lets a script authenticate without a username and password. Scripts
should always use a token rather than a person's login, because a token can be
revoked by itself.

A token carries the same access as a signed-in user.

### Creating a token

1. Open **API Tokens**.
2. Enter a **Label** that says what the token is for, such as `backup-script`. Labels
   can be up to 31 characters.
3. Click **Create token**.

The token appears once, in the form `ab12cd34.<secret>`.

!!! warning "Copy the token straight away"
    The full token is shown only at creation. The board keeps a hash of it and
    nothing more, so it cannot be displayed again. If you lose it, revoke it and
    create a new one.

The board holds up to 8 tokens.

### Using a token

Send the token in an `Authorization` header with every request:

```bash
curl -H "Authorization: Bearer <token>" http://<address>/api/status
```

For example, to switch the power supply on and then check the result:

```bash
curl -H "Authorization: Bearer <token>" http://<address>/api/power/on
```

```bash
curl -H "Authorization: Bearer <token>" http://<address>/api/power
```

HTTP Basic authentication (`curl -u user:password`) is not supported. The full list
of endpoints is in the
[API reference](../../api/index.md).

!!! tip "Use HTTPS for tokens you care about"
    Over plain HTTP the token crosses the network unencrypted. Use `https://` where
    you can. With the default self-signed certificate, `curl` needs `-k`, or better,
    upload your own certificate on the **HTTP** page.

### Revoking a token

Under **Existing tokens**, each token is listed by its ID (the part before the dot)
and its label. Click the revoke control next to one and confirm. Anything using that
token stops working immediately.

Tokens survive restarts and firmware upgrades, and stay valid until you revoke them.
A [factory reset](firmware-and-reset.md#factory-reset) removes them all.

Next: [Firmware and reset](firmware-and-reset.md).
