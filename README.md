# Receipt tracker

Take a photo of a receipt, check what Claude reads from it, and save it to an expense table you can download as CSV.

## Put it online with GitHub Pages
1. Create a repository and upload `index.html` and `README.md`.
2. Go to Settings > Pages. Under "Build and deployment", choose "Deploy from a branch", then `main` and `/ (root)`.
3. Open the address GitHub shows, on your phone.

## API key
Create a key at https://platform.claude.com and paste it into the app. API use is billed separately from a Claude subscription.

- Never put the key in the code or commit it.
- The key is saved in your browser's storage. Use this for personal use, on your own device, with a spending limit set. For an app other people use, move the API call to a server.
- GitHub Pages sites under one account share browser storage, so don't host untrusted pages there.

## Your data
Expenses are saved only in this browser. Download the CSV regularly as a backup.
