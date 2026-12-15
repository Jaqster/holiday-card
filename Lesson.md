# 🎁 Lesson: Build and Ship a Holiday Card with HTML, CSS, JavaScript, and GitHub Pages

**Level:** Beginner (no prior web development experience needed)
**Time:** 45–60 minutes
**Materials:** A computer with a web browser and a free [GitHub account](https://github.com/signup) for each student. Students can use [github.dev](https://github.dev) (press `.` on any repository), Codespaces, or any text editor.

---

## 🎯 Learning objectives

By the end of this lesson, students will be able to:

1. Explain the roles of **HTML** (structure), **CSS** (style), and **JavaScript** (behavior).
2. Edit text, colors, and animation timing in a real website.
3. Use Git and GitHub to **fork**, **commit**, and **publish** a site with GitHub Pages.
4. Explain why accessibility features, such as reduced motion and keyboard support, matter.

---

## 🧑‍🏫 Before class (teacher prep, about 10 minutes)

1. Fork this repository and turn on GitHub Pages. Follow the steps in the [README](README.md#-publish-your-own-copy-on-github-pages).
2. Optional: In the repository's **Settings**, select **Template repository**. Students can then click **Use this template**.
3. Optional: Create a [GitHub Classroom](https://classroom.github.com/) assignment that uses this repository as the starter code.
4. Open your published card so you can project it at the start of class.

---

## 📋 Lesson plan

| Time | Activity |
|---|---|
| 0–5 min | Hook: show the live card |
| 5–15 min | Explore: right-click the card, select **Inspect**, and see the three languages |
| 15–35 min | Build: customize the card through guided challenges |
| 35–45 min | Ship: commit the changes and publish with GitHub Pages |
| 45–60 min | Share and reflect: gallery walk and exit ticket |

### 1. Hook (5 min)
Project the card. Open the gift and click **Pause animations**. Ask students:
> "What parts of this page do you think are *content*, what parts are *style*, and what parts *move or react*?"

Write their answers in three columns: **HTML / CSS / JS**.

### 2. Explore (10 min)
Have students open the card, right-click it, and select **Inspect** to open the developer tools.

- In the **Elements** panel, find `<h1 class="headline">`. **This is HTML**, which gives the page its structure.
- Click the element and find `font-size` in the **Styles** panel. Change it live. **This is CSS**, which controls how the page looks.
- In the **Console**, type `burstConfetti(300, 300)` and press Enter. 🎉 **This is JavaScript**, which controls behavior.

> 💡 Point out that changes made in the browser's developer tools disappear when you refresh the page. To make permanent changes, you edit the files and commit them.

### 3. Build (20 min)
Each student forks or uses the template to create their own copy. Then they open it in github.dev by pressing `.` on the repository page. Students complete the challenges in order. Fast finishers can try the 🌶️ spicy challenges.

**Challenge 1: Make it yours (HTML and JS text)**
In `script.js`, change `recipient`, `message`, and `signature` in the `CARD` object.

**Challenge 2: Recolor it (CSS variables)**
In `styles.css`, change at least two variables in `:root`. Discuss how one variable can update many places on the page.

**Challenge 3: Control the weather (JS numbers)**
Change `snowflakes` to `400`, then to `10`. In `makeFlake`, make the snow fall faster or slower.

**Challenge 4: Change the rhythm (CSS animation)**
In `styles.css`, change the `twinkle` duration from `1.8s` to `0.5s`. Then change the `@keyframes wiggle` angles.

🌶️ **Spicy 1:** Add a new item to the `stats` array, such as `"☕ Cups of cocoa: ∞"`.
🌶️ **Spicy 2:** Add a second line of text under the headline in `index.html` and style it in `styles.css`.
🌶️ **Spicy 3:** Change the snow into a different shape, such as squares (use `ctx.fillRect`) or stars.
🌶️🌶️ **Extra spicy:** Make clicking anywhere on the page call `burstConfetti(event.clientX, event.clientY)`.

### 4. Ship (10 min)
1. In github.dev, open the **Source Control** panel. Write a clear commit message, such as `Personalize card for Room 204`, and commit the changes.
2. Go to **Settings → Pages**. Set the source to **Deploy from a branch**, then choose `main` and `/ (root)`.
3. After a minute or two, visit `https://<username>.github.io/<repo-name>/`. 🎉

Discuss: *"You just deployed a website. What happens if you make another commit?"* (Pages rebuilds the site automatically.)

### 5. Share and reflect (5–15 min)
- **Gallery walk:** Students paste their Pages URLs into a shared doc, then visit and celebrate each other's cards.
- **Exit ticket:** Students answer these questions:
  1. Name one thing you changed with HTML, one with CSS, and one with JavaScript.
  2. What is a *commit*?
  3. Why does the card have a **Pause animations** button?

---

## ♿ Accessibility discussion

Use the card to start a short conversation about inclusive design:
- **Motion sensitivity:** Some people get dizzy or distracted by animation. The card respects the operating system's **reduce motion** setting (`prefers-reduced-motion`) and includes a pause button.
- **Keyboard users:** The gift is a `<button>`, not a `<div>`, so pressing Tab and then Enter opens it.
- **Screen readers:** Decorative elements use `aria-hidden="true"`, so screen readers skip them.

Ask students: *"Who might struggle with our card, and how could we help them?"*

---

## 📏 Simple rubric

| Criteria | Got it ✅ | Almost 🟡 |
|---|---|---|
| Content | The message and recipient are personalized | Default text remains |
| Style | At least two CSS changes are visible | One or no style changes |
| Behavior | At least one JavaScript value is changed and working | The page shows errors or has no changes |
| Shipping | The card is live on GitHub Pages with a clear commit message | The card isn't published |

---

## 🧩 Extensions and differentiation
- **Younger or newer students:** Have them complete only Challenges 1 and 2 in pairs.
- **Advanced students:** Add a sound toggle, make the colors change with the time of day, or build a different seasonal theme (new year, winter, or a cultural celebration of their choice).
- **Collaboration:** Have students open a **pull request** to a classmate's card that adds a kind note to their `stats` list.
- **Keep learning:** Try [GitHub Skills](https://skills.github.com/) courses such as *Introduction to GitHub* and *GitHub Pages*.

## ✅ Troubleshooting
| Problem | Fix |
|---|---|
| The Pages URL shows a 404 error | Wait 1–2 minutes. Confirm that the source is `main` and `/ (root)` and that `index.html` is at the root. |
| The changes don't appear | Hard-refresh the page (Ctrl+Shift+R or Cmd+Shift+R) and check that you committed the changes. |
| The page is blank or the animations stopped | Open the developer tools **Console** and look for a red error. It's often a missing comma or quotation mark in `CARD`. |

Happy teaching, and happy holidays from the GitHub Education team! 💚
