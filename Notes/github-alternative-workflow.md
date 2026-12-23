# Github

## Clone over SSH on port 443

Use this when the network blocks GitHub's normal SSH port 22. Add this host alias to `$HOME\.ssh\config` (create the file if needed):

```sshconfig
Host github-shack
	HostName ssh.github.com
	User git
	Port 443
	IdentityFile ~/.ssh/id_ed25519_shack
	IdentitiesOnly yes
```

The public key at `$HOME\.ssh\id_ed25519_shack.pub` must be added to the `shackofnoreturn` GitHub account. Test the connection; GitHub should greet `shackofnoreturn`:

```powershell
ssh -T git@github-shack
```

Clone a repository using the alias in place of `github.com`:

```powershell
git clone git@github-shack:shackofnoreturn/<repo>.git
```

For example:

```powershell
git clone git@github-shack:shackofnoreturn/vortex-extension-final-fantasy-ix.git
```

If a failed clone leaves a partial destination that Git cannot remove, retry with a different destination name rather than overwriting it:

```powershell
git clone git@github-shack:shackofnoreturn/<repo>.git .\<repo>-443
```

## Use an existing clone

Open a terminal in the repository directory and inspect its current remote:

```powershell
git remote -v
```

Change `origin` to use the SSH alias and the `shackofnoreturn` repository path:

```powershell
git remote set-url origin git@github-shack:shackofnoreturn/<repo>.git
git remote -v
```

Confirm the SSH identity, then fetch and update the current branch if it can be fast-forwarded:

```powershell
ssh -T git@github-shack
git fetch origin
git pull --ff-only
```

Optionally set the commit author for this repository (this does not control push authentication):

```powershell
git config user.name "Your Name"
git config user.email "your-shackofnoreturn-email"
```

After making and committing changes, push the current branch and set its upstream on the first push:

```powershell
git push -u origin (git branch --show-current)
```
