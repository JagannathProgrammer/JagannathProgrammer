<!-- Neon Top Wave -->
<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:00d2ff,50:6a11cb,100:ff007f&height=120&section=header" width="100%" />
</p>

<!-- Typing Title & Tagline -->
<p align="center">
  <a href="https://git.io/typing-svg">
    <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=700&size=34&duration=3000&pause=1000&color=38BDF8&center=true&vCenter=true&width=600&lines=JagannathKarmakar" alt="Jagannath Karmakar" />
  </a>
</p>

<p align="center">
  <strong>💻 Software Developer &nbsp;|&nbsp; 🚀 Tech Enthusiast</strong>
  <br />
  <code>| Code • Learn • Build • Grow |</code>
</p>

<!-- Social & Support Badges -->
<p align="center">
  <a href="https://linkedin.com/in/YOUR_LINKEDIN" target="_blank">
    <img src="https://img.shields.io/badge/LINKEDIN-0077B5?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" />
  </a>
  <a href="https://instagram.com/YOUR_INSTAGRAM" target="_blank">
    <img src="https://img.shields.io/badge/INSTAGRAM-E4405F?style=for-the-badge&logo=instagram&logoColor=white" alt="Instagram" />
  </a>
  <a href="https://facebook.com/YOUR_FACEBOOK" target="_blank">
    <img src="https://img.shields.io/badge/FACEBOOK-1877F2?style=for-the-badge&logo=facebook&logoColor=white" alt="Facebook" />
  </a>
  <a href="mailto:YOUR_EMAIL@gmail.com">
    <img src="https://img.shields.io/badge/GMAIL-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Gmail" />
  </a>
  <br />
  <a href="https://paypal.me/YOUR_PAYPAL" target="_blank">
    <img src="https://img.shields.io/badge/SUPPORT_ME-00457C?style=for-the-badge&logo=paypal&logoColor=white" alt="Support Me" />
  </a>
</p>

<!-- Profile Views Counter -->
<p align="center">
  <img src="https://komarev.com/ghpvc/?username=JagannathProgrammer&label=PROFILE%20VIEWS&color=00d2ff&style=for-the-badge" alt="Profile Views" />
</p>

<!-- Neon Gradient Divider -->
<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=rect&color=0:0066ff,50:00d2ff,100:00ff9d&height=4" width="100%" />
</p>



## 👨‍💻 About Me

```javascript
class Developer {
  constructor() {
    this.name = "JagannathProgrammer";
    this.role = "Software Developer";
    this.interests = [
      "Programming",
      "Web Development",
      "Artificial Intelligence",
      "Technology"
    ];
    this.motto = "Code. Learn. Build. Repeat.";
  }

  sayHello() {
    return "Thanks for visiting my GitHub!";
  }
}

const me = new Developer();
```


name: Generate Snake

on:
  # Runs automatically every day at midnight UTC
  schedule:
    - cron: "0 0 * * *"
  # Allows you to run the workflow manually from the Actions tab
  workflow_dispatch:
  # Runs whenever you push to the main branch
  push:
    branches:
      - main

jobs:
  generate:
    permissions:
      contents: write
    runs-on: ubuntu-latest
    timeout-minutes: 5

    steps:
      - name: Generate GitHub Contributions Snake
        uses: Platane/snk/svg-only@v3
        with:
          github_user_name: ${{ github.repository_owner }}
          outputs: |
            dist/github-snake.svg
            dist/github-snake-dark.svg?palette=github-dark

      - name: Push Snake SVGs to the output branch
        uses: crazy-max/ghaction-github-pages@v4
        with:
          target_branch: output
          build_dir: dist
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
