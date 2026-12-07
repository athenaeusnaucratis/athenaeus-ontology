# Registering w3id.org/athenaeus

These two files are a copy kept here for reference. They take effect only once they are in
the w3id.org repository. Steps, from the GitHub account `athenaeusnaucratis`:

1. Replace `<YOUR NAME AS YOU WANT IT SHOWN>` in both files in `ids/athenaeus/`.
2. Open https://github.com/perma-id/w3id.org and press **Fork**.
3. In your fork, create `ids/athenaeus/.htaccess` and `ids/athenaeus/README.md` with the
   contents of the two files here. Change nothing outside `ids/athenaeus/`.
4. Open a pull request from your fork. Title: `Add /athenaeus/ redirect`.
5. Automated checks run on the pull request; fix anything they flag under "Files changed".
6. After it is merged, https://w3id.org/athenaeus/ should forward to https://athenaeus.ai/.
