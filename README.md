# Samarth Srivastava — Portfolio

A static portfolio site: one `index.html` with no build step and no dependencies.

## Deploy on Vercel (easiest)
1. Push this folder to a new GitHub repo, for example `sam18-VK/portfolio`.
2. Go to vercel.com, choose **Add New → Project**, and import the repo.
3. Framework preset: **Other**. Leave the build command empty and keep the output directory as `./`.
4. Click **Deploy**. Your site will be live at `https://<project-name>.vercel.app`.

## Deploy on Render
1. Push this folder to GitHub.
2. Go to render.com, choose **New → Static Site**, and connect the repo.
3. Leave the build command empty and set the publish directory to `.`.
4. Click **Create Static Site**. Your site will be live at `https://<name>.onrender.com`.

Static sites on Render don't spin down, so they don't have the cold-start delay that Render's free web services have.

## Updating
Edit `index.html` and push. Both hosts redeploy automatically on every push.

## Then update your resume
Replace `samarthbro1.wixsite.com/newsblogs` with your new URL in both places it appears: the header and **Online Profiles**.
