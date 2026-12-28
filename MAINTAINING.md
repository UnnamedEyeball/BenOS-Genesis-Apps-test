# Reviewing and publishing apps

## One-time setup on GitHub

1. **Settings → Actions → General → Workflow permissions**: allow *Read and write*, so the
   catalog can be rebuilt after a merge.
2. If `main` is protected, let GitHub Actions push to it.

## Reviewing a pull request

1. Wait for **Check submission** to pass, and read its warnings. A warning is something
   to look at, not proof of a problem.
2. Open `app.html` and search for the web addresses the report lists.
3. Download the file and open it in BenOS **Files**. Use it for a few minutes, including on a phone.
4. Check the name, icon and description. Is it really theirs?
5. If another submission was merged since the check ran, update the branch and re-run the check before merging.
6. Merge and wait for **Build catalog** to publish both the catalog and registry.

The check looks for common problems. It cannot prove an app is safe, so your review is the real gate.

**Before you merge, open the Files changed tab. Every file must be inside `community/<their id>/`.**
Never merge a submission that touches anything else, even with a green tick: a pull request
that edits `.github/` can change the check itself.

GitHub may ask you to **Approve and run** the check for a first-time contributor. Look at
Files changed first.

**Check submission** is meant for developers' pull requests. It will fail on your own pull
requests that change other files; that is expected.

## Apps from the form or email

```
node tools/add.js their-file.html --id com.name.app --name "App" --developer "Name" \
  --tagline "One line" --description "A few lines" --category Games --github-user theirname
node tools/build-catalog.js
```

If they have no GitHub account, use your own username as `--github-user`, so that only you
can change the app.

## Verified badge and developer names

After confirming an app, add its id to `verifiedApps` in `curation.json`.
Each app gets its own badge. Remove the id to withdraw it.

A developer name in a hand-written listing or another owner's app needs a mapping.
After checking who owns it, add a pair such as `"Saturn 64": "theirlogin"` to
`developerOwners`. This reserves the name for that account. See [the submission rules](SUBMITTING.md)
for name and length limits.

## Ownership and transfers

`registry.json` keeps the owner, GitHub account id, version, name, developer and removal
status for every community id. Keep removed entries. The check uses the account id
when available and falls back to the login. Only the owner can delete an app.
Every edit or return needs a version higher than both the base and the registry.

Confirm a transfer with both owners. Update `owner` and `ownerId` in the registry
and `github_user` in the listing together. Review the badge and developer mapping.
For a login rename, keep the numeric id. Submit these edits as a maintainer.

## Building and removing apps

Run `node tools/build-catalog.js` locally or start **Build catalog** in Actions.
Local builds leave new account ids null. Actions fills them in through GitHub.
If validation or a lookup fails, fix the reported problem and run the workflow again.
Use `node tools/build-catalog.js --check` to check both files without writing.

Delete an app's folder to remove its listing. The next build marks it removed.
People who installed it keep their copy.

## Editing your own apps

Edit `StoreApps.json5` by hand as before. Leave the block between the
`community apps` markers alone: it is rebuilt automatically.
