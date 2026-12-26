# Demo Project

Practice website deployed on **AWS EC2 (Apache2)** and **GitHub Pages** from the `master` branch.

## Live Links
- **GitHub Pages (HTTPS):** https://radhasolanki4143.github.io/demo-project-/
- **AWS EC2 (Apache2):** http://16.176.203.1 *(note: EC2 public IP may change if the instance is stopped or restarted)*

## Project Files
- `index.html` — main webpage
- `style.css` — styling
- `error.html` — error page
- `images/` — website images

---

## Commands Used (Complete Workflow)

### 1. Set Up Git Identity (EC2 Terminal)
```bash
git config --global user.name "radhasolanki4143"
git config --global user.email "your-github-email@example.com"

2. Clone the Repository (master branch)
mkdir -p ~/projects && cd ~/projects && git clone -b master [https://github.com/radhasolanki4143/demo-project-.git](https://github.com/radhasolanki4143/demo-project-.git) && cd demo-project-

3. Verify Remote, Branch, and Files
git remote -v && git branch && ls -la

4. Deploy to Apache2 on AWS EC2
(If Apache2 is not installed yet, run apt update && apt install -y apache2 first.)
rm -rf /var/www/html/*
cp -r ./* /var/www/html/ && chown -R www-data:www-data /var/www/html && systemctl restart apache2 && systemctl is-active apache2

5. Pull Future Updates to EC2
git -C ~/projects/demo-project- pull origin master 
cp -r ~/projects/demo-project-/. /var/www/html/ 
chown -R www-data:www-data /var/www/html
 systemctl reload apache2

6. Push Local Changes to GitHub
git add .
git commit -m "Update demo project"
git push origin master
