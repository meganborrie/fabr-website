# FABR website

A simple one-page website for FABR. Everything lives in `index.html`.

## Put it on Railway

1. Create a new GitHub repository and upload these files (`index.html`,
   `package.json`, `README.md`).
2. In Railway, choose **New Project > Deploy from GitHub repo** and pick it.
3. Railway installs and runs it automatically using `npm start`.
4. Under **Settings > Networking**, click **Generate Domain** to get a link,
   or **Custom Domain** to use your own (for example fabr.co.nz). Railway
   shows the DNS record to add with your domain provider.

Any change you push to GitHub updates the live site.

## Preview on your own computer

With Node installed, run `npm install` then `npm start`, and open
http://localhost:3000
