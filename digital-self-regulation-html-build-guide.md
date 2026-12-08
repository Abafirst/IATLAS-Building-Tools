# Build the Self-Regulation Tool Demos: Step-by-Step HTML Guide

Recording companion for **Tech for Self-Regulation: Tools for You and the People You Support.**
Each tool is one standalone HTML file that matches `demos/self-regulation/` on main. Type each step in order, top to bottom. When you finish a tool, your file is identical to the finished demo.

Non-clinical educational examples. Use fictional labels only. No accounts, internet, or saved data.

## Part 0: Set up (record once, about 5 minutes)

1. **Install a plain-text code editor.** Use Visual Studio Code (free, Windows or Mac). Do not use Word or Google Docs; they add hidden formatting.
   - Mac users who must use TextEdit: choose **Format > Make Plain Text** before typing.
   - Windows users who must use Notepad: when saving, set **Save as type** to **All files**.
2. **Make a folder** on your Desktop named `self-regulation-tools`.
3. **Open the folder in VS Code:** File > Open Folder > choose `self-regulation-tools`.
4. **Create a file:** File > New File, then File > Save As, and name it exactly as shown for each tool (for example `choice-spinner.html`). The name must end in `.html`.
5. **Open it in a browser:** find the file in your folder and double-click it, or drag it into Chrome or Edge. The address bar starts with `file://`. That means it is running only on your computer.
6. **The edit-save-refresh loop:** type in the editor, press **Ctrl+S** (Windows) or **Cmd+S** (Mac) to save, then press **F5** or **Cmd+R** in the browser to see the change.

### Typing rules for beginners
- Type quote marks as straight quotes (`"` and `'`). Curly quotes copied from Word or slides will break the code.
- Spelling and capitals matter in `id="..."` names and code. `pick` and `Pick` are different.
- Spaces at the start of lines (indentation) are only for readability. They do not change how the page works.
- Every opening tag like `<main>` needs a matching closing tag like `</main>`.
- Type everything inside a code box exactly. The text after each box explains what you just typed.

### If something does not work
1. Save the file and refresh the browser.
2. Open the browser console: press **F12** (or **Cmd+Option+J** on Mac) and choose **Console**. A red message gives the line number of the mistake.
3. Common causes: a missing `)` or `}`, a misspelled `id`, a curly quote, or a missing `;`.
4. Compare your file with the finished one in `demos/self-regulation/`.

### Recording pattern for every tool
**Why and when to use it** (30 seconds) > **Build** (typing steps) > **Test it** > **Safety line** > "Pause the video and build yours."

---

## 1. Coping-choice spinner

**File name:** `choice-spinner.html`

**What it does:** Offers a random optional idea from a list the person can pick or edit.

Create a new file and save it as `choice-spinner.html` before typing.

### Step 1: Start the page

```html
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <meta http-equiv="Content-Security-Policy" content="default-src 'none'; style-src 'unsafe-inline'; script-src 'unsafe-inline'; base-uri 'none'; form-action 'none'">
  <title>Choice Spinner — offline demo</title>
```

Type the opening lines. `<!doctype html>` tells the browser this is a web page. `charset` makes letters display correctly, and `viewport` makes it fit phones. The long `Content-Security-Policy` line is your privacy lock: it blocks the page from loading or sending anything over the internet. Type it exactly, including every quote mark and semicolon. The `<title>` is the text shown on the browser tab.

### Step 2: Add the look (CSS)

```html
  <style>
    :root { color-scheme: light; font-family: system-ui, sans-serif; color: #172033; background: #f5f8fc; }
    body { margin: 0; padding: 1.25rem; }
    main { max-width: 46rem; margin: auto; }
    .panel { padding: 1rem; margin: 1rem 0; border: 1px solid #ccd6e2; border-radius: 1rem; background: white; }
    label { display: block; font-weight: 650; margin: .75rem 0 .35rem; }
    textarea { box-sizing: border-box; width: 100%; min-height: 8rem; padding: .7rem; font: inherit; }
    select { min-height: 2.75rem; max-width: 100%; font: inherit; }
    button { min-height: 2.75rem; margin: .35rem .35rem .35rem 0; padding: .55rem .9rem; border: 2px solid #243b64; border-radius: .6rem; color: #172033; background: #fff; font: inherit; font-weight: 650; cursor: pointer; }
    button:focus-visible, textarea:focus-visible, select:focus-visible { outline: 3px solid #c05621; outline-offset: 3px; }
    .actions { display: flex; flex-wrap: wrap; gap: .35rem; }
    .wheel { display: grid; place-items: center; width: min(16rem, 70vw); aspect-ratio: 1; margin: 1rem auto; border: .6rem solid #fff; border-radius: 50%; background: conic-gradient(#c9e6d3 0 25%, #f5dfb2 25% 50%, #cbd9f1 50% 75%, #f2c9c7 75%); box-shadow: 0 0 0 1px #ccd6e2; text-align: center; }
    .wheel span { max-width: 9rem; padding: .5rem; border-radius: .6rem; background: #fff; font-weight: 700; }
    #result { min-height: 3rem; padding: .75rem; border-radius: .6rem; background: #eef4fa; }
    .muted { color: #45546a; }
    footer { margin: 1rem 0; font-size: .95rem; }
  </style>
</head>
```

Everything between `<style>` and `</style>` controls appearance only. You can change colors later; for now type it as shown. Key safety choices: `min-height: 2.75rem` makes buttons big enough to tap, and the `:focus-visible` outline shows keyboard users where they are.

### Step 3: Add the heading and instructions

```html
<body>
  <main>
    <h1>Choice Spinner</h1>
    <p>Use this wheel to suggest an idea, not to make a decision for you. Every idea is optional. You can edit the list, pass, or stop.</p>
```

This is the visible part of the page. The opening paragraph tells the person, in plain words, that the tool is optional and they can stop.

### Step 4: Add the controls

```html
    <section class="panel" aria-labelledby="options-heading">
      <h2 id="options-heading">Your optional ideas</h2>
      <label for="wheel">Which wheel would you like?</label>
      <select id="wheel">
        <option value="pause">Pause ideas</option>
        <option value="support">Support ideas</option>
        <option value="custom">My own wheel (edit below)</option>
      </select>
      <label for="options">One idea per line</label>
      <textarea id="options" spellcheck="false">Take a pause
Stretch if comfortable
Get a drink
Ask for help
Choose another way
Pass for now</textarea>
      <div class="actions">
        <button id="update" type="button">Use this list</button>
        <button id="pick" type="button">Suggest an idea</button>
        <button id="clear" type="button">Clear suggestion</button>
        <button id="pass" type="button">Pass / stop</button>
      </div>
      <div class="wheel" aria-hidden="true"><span>Choose or pass</span></div>
      <p id="result" role="status" aria-live="polite">No idea selected. The list is only a set of options.</p>
      <p class="muted">Nothing is saved or sent. Your choices stay in this browser tab.</p>
    </section>
  </main>
```

Add the wheel menu (`<select>`), the editable list (`<textarea>`, one idea per line), and four buttons. Each control has an `id` (like `id="pick"`); the JavaScript uses these names to find them, so spell them exactly. `role="status" aria-live="polite"` on the result line makes screen readers announce each new message. The colored wheel is decoration only, so it has `aria-hidden="true"`.

### Step 5: Start the behavior (JavaScript): find the page parts

```html
  <script>
    (function () {
      var options = document.getElementById('options');
      var result = document.getElementById('result');
      var pick = document.getElementById('pick');
      var wheel = document.getElementById('wheel');
      var lists = {
        pause: options.value,
        support: 'Ask for help\nChoose a quieter space\nUse a communication support\nChoose another way\nPass for now',
        custom: ''
      };
      var currentWheel = wheel.value;
```

`(function () {` keeps your code private to this page. Each `var ... = document.getElementById(...)` line finds one control by its `id`. The `lists` object stores the three wheels; the custom wheel starts empty.

### Step 6: Switch wheels without losing edits

```html
      wheel.addEventListener('change', function () {
        lists[currentWheel] = options.value;
        currentWheel = wheel.value;
        options.value = lists[currentWheel];
        result.textContent = 'Wheel changed. Edit these ideas, choose directly, or pass.';
      });
```

When the person chooses a different wheel, save what is in the box now, then load the new wheel's list.

### Step 7: Read the list

```html
      function getIdeas() {
        return options.value.split(/\r?\n/).map(function (item) { return item.trim(); }).filter(Boolean);
      }
```

This splits the box into lines, trims spaces, and drops blank lines.

### Step 8: "Use this list" button

```html
      document.getElementById('update').addEventListener('click', function () {
        var ideas = getIdeas();
        result.textContent = ideas.length ? 'List ready: ' + ideas.length + ' optional ideas. You can change or pass.' : 'The list is empty. Add an idea or pass.';
      });
```

Counts the ideas and confirms the list is ready, or says it is empty.

### Step 9: "Suggest an idea" button

```html
      pick.addEventListener('click', function () {
        var ideas = getIdeas();
        if (!ideas.length) {
          result.textContent = 'There are no ideas to suggest. Add one, or pass.';
          return;
        }
        result.textContent = 'Optional idea: ' + ideas[Math.floor(Math.random() * ideas.length)] + '. You can use it, choose another, or pass.';
      });
```

`Math.random()` picks one idea. The message always says it is optional: use it, choose another, or pass.

### Step 10: "Clear" and "Pass / stop" buttons

```html
      document.getElementById('clear').addEventListener('click', function () {
        result.textContent = 'Suggestion cleared. You can choose, edit the list, or pass.';
      });
      document.getElementById('pass').addEventListener('click', function () {
        result.textContent = 'Passed. No idea is required. You can stop here.';
      });
    })();
```

These only change the message. Passing never requires a reason.

### Step 11: Close the file

```html
  </script>
</body>
</html>
```

Type the final closing tags. Every tag you opened (`<script>`, `<body>`, `<html>`) is now closed. **Save** the file, then go to **Test it**.

### Test it

Save, then open or refresh the file in the browser.

1. Switch between Pause ideas, Support ideas, and My own wheel.
2. Type your own fictional ideas, click **Use this list**, then **Suggest an idea** a few times.
3. Click **Clear suggestion**, then **Pass / stop**.
4. Empty the box and click **Suggest an idea**: it should ask you to add one or pass.
5. Use only Tab, Enter, and Space to repeat the test.

**Safety line to say on camera:** "A suggestion is not an instruction. Choosing directly or passing is always valid."

---

## 2. Perspective-taking prompt spinner

**File name:** `perspective-taking-spinner.html`

**What it does:** Offers a reflection prompt that invites curiosity without guessing what someone else thinks.

Create a new file and save it as `perspective-taking-spinner.html` before typing.

### Step 1: Start the page

```html
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <meta http-equiv="Content-Security-Policy" content="default-src 'none'; style-src 'unsafe-inline'; script-src 'unsafe-inline'; base-uri 'none'; form-action 'none'">
  <title>Perspective-Taking Prompt Spinner — offline demo</title>
```

Type the opening lines. `<!doctype html>` tells the browser this is a web page. `charset` makes letters display correctly, and `viewport` makes it fit phones. The long `Content-Security-Policy` line is your privacy lock: it blocks the page from loading or sending anything over the internet. Type it exactly, including every quote mark and semicolon. The `<title>` is the text shown on the browser tab.

### Step 2: Add the look (CSS)

```html
  <style>
    :root { color-scheme: light; font-family: system-ui, sans-serif; color: #172033; background: #f5f8fc; }
    body { margin: 0; padding: 1.25rem; }
    main { max-width: 46rem; margin: auto; }
    .panel { padding: 1rem; margin: 1rem 0; border: 1px solid #ccd6e2; border-radius: 1rem; background: white; }
    label { display: flex; align-items: center; gap: .5rem; min-height: 2.75rem; margin: .7rem 0; }
    input[type="checkbox"] { width: 1.2rem; height: 1.2rem; vertical-align: middle; }
    button { min-height: 2.75rem; margin: .35rem .35rem .35rem 0; padding: .55rem .9rem; border: 2px solid #243b64; border-radius: .6rem; color: #172033; background: #fff; font: inherit; font-weight: 650; cursor: pointer; }
    button:focus-visible, input:focus-visible { outline: 3px solid #c05621; outline-offset: 3px; }
    #prompt { min-height: 4rem; padding: 1rem; border-radius: .6rem; background: #eef4fa; font-size: 1.2rem; }
    .muted { color: #45546a; }
  </style>
</head>
```

Everything between `<style>` and `</style>` controls appearance only. You can change colors later; for now type it as shown. Key safety choices: `min-height: 2.75rem` makes buttons big enough to tap, and the `:focus-visible` outline shows keyboard users where they are.

### Step 3: Add the heading and instructions

```html
<body>
  <main>
    <h1>Perspective-Taking Prompt Spinner</h1>
    <p>Choose a reflection prompt if you want one. A prompt can invite curiosity, but it cannot tell you what another person thinks or feels.</p>
```

This is the visible part of the page. The opening paragraph tells the person, in plain words, that the tool is optional and they can stop.

### Step 4: Add the controls

```html
    <section class="panel" aria-labelledby="controls">
      <h2 id="controls">Optional prompts</h2>
      <fieldset>
        <legend>Include a prompt</legend>
        <label><input type="checkbox" class="prompt-choice" value="What information might I be missing?" checked> What information might I be missing?</label>
        <label><input type="checkbox" class="prompt-choice" value="What could I ask instead of guessing?" checked> What could I ask instead of guessing?</label>
        <label><input type="checkbox" class="prompt-choice" value="What are a few possible explanations?" checked> What are a few possible explanations?</label>
        <label><input type="checkbox" class="prompt-choice" value="How can I offer a choice or check what would help?" checked> How can I offer a choice or check what would help?</label>
        <label><input type="checkbox" class="prompt-choice" value="In this fictional story, how might the person feel? Consider several possibilities, or ask rather than assume." checked> How might the person feel? We cannot know without asking.</label>
        <label><input type="checkbox" class="prompt-choice" value="What could the person need? How could I ask them without assuming?" checked> What could they need? How could I ask?</label>
        <label><input type="checkbox" class="prompt-choice" value="I can pass and return to this later." checked> I can pass and return to this later.</label>
      </fieldset>
      <button id="spin" type="button">Choose a prompt</button>
      <button id="pass" type="button">Pass for now</button>
      <p id="prompt" role="status" aria-live="polite">No prompt selected. You do not need to explain or share anything.</p>
      <p class="muted">Do not enter or share personal details. Nothing is saved or sent.</p>
    </section>
  </main>
```

Each checkbox is one prompt. The `value` holds the full prompt text; the `class="prompt-choice"` lets the code find them all. Wrapping each checkbox inside its `<label>` makes the words clickable too.

### Step 5: Start the behavior (JavaScript): find the page parts

```html
  <script>
    (function () {
      var prompt = document.getElementById('prompt');
```

Finds the message line where a prompt will appear.

### Step 6: Collect the checked prompts

```html
      function selectedPrompts() {
        return Array.prototype.slice.call(document.querySelectorAll('.prompt-choice:checked')).map(function (item) {
          return item.value;
        });
      }
```

`querySelectorAll('.prompt-choice:checked')` finds every checked box and keeps its text.

### Step 7: "Choose a prompt" and "Pass" buttons

```html
      document.getElementById('spin').addEventListener('click', function () {
        var prompts = selectedPrompts();
        if (!prompts.length) {
          prompt.textContent = 'No prompts selected. You can choose one, or pass.';
          return;
        }
        prompt.textContent = prompts[Math.floor(Math.random() * prompts.length)] + ' You may reflect privately, ask directly if appropriate, or pass.';
      });
      document.getElementById('pass').addEventListener('click', function () {
        prompt.textContent = 'Passed. You do not have to guess, explain, or share.';
      });
    })();
```

Shows one random checked prompt, followed by the reminder that the person may reflect privately, ask, or pass. If nothing is checked, it says so instead of failing.

### Step 8: Close the file

```html
  </script>
</body>
</html>
```

Type the final closing tags. Every tag you opened (`<script>`, `<body>`, `<html>`) is now closed. **Save** the file, then go to **Test it**.

### Test it

Save, then open or refresh the file in the browser.

1. Click **Choose a prompt** several times.
2. Uncheck some prompts and repeat.
3. Uncheck all prompts and click again: you should see the "No prompts selected" message.
4. Click **Pass for now**.

**Safety line to say on camera:** "Prompts invite curiosity. We cannot know what someone feels without asking."

---

## 3. Feelings thermometer

**File name:** `feelings-thermometer.html`

**What it does:** An optional, unsaved 1-5 self-description where the person defines the meaning.

Create a new file and save it as `feelings-thermometer.html` before typing.

### Step 1: Start the page

```html
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <meta http-equiv="Content-Security-Policy" content="default-src 'none'; style-src 'unsafe-inline'; script-src 'unsafe-inline'; base-uri 'none'; form-action 'none'">
  <title>Feelings Thermometer - offline demo</title>
```

Type the opening lines. `<!doctype html>` tells the browser this is a web page. `charset` makes letters display correctly, and `viewport` makes it fit phones. The long `Content-Security-Policy` line is your privacy lock: it blocks the page from loading or sending anything over the internet. Type it exactly, including every quote mark and semicolon. The `<title>` is the text shown on the browser tab.

### Step 2: Add the look (CSS)

```html
  <style>
    :root { color-scheme: light; font-family: system-ui, sans-serif; color: #172033; background: #f5f8fc; }
    body { margin: 0; padding: 1.25rem; }
    main { max-width: 46rem; margin: auto; }
    .panel { padding: 1rem; border: 1px solid #ccd6e2; border-radius: 1rem; background: white; }
    .levels { display: flex; flex-wrap: wrap; gap: .75rem; margin: 1rem 0; }
    button { min-width: 2.75rem; min-height: 2.75rem; padding: .6rem 1rem; border: 2px solid #243b64; border-radius: .6rem; background: white; color: inherit; font: inherit; cursor: pointer; }
    button[aria-pressed="true"] { background: #dbe8ed; border-width: 4px; }
    :focus-visible { outline: 3px solid #c05621; outline-offset: 3px; }
    label { display: block; margin: .75rem 0; }
    input { box-sizing: border-box; width: 100%; min-height: 2.75rem; padding: .5rem; font: inherit; }
    #status { min-height: 3rem; }
  </style>
</head>
```

Everything between `<style>` and `</style>` controls appearance only. You can change colors later; for now type it as shown. Key safety choices: `min-height: 2.75rem` makes buttons big enough to tap, and the `:focus-visible` outline shows keyboard users where they are.

### Step 3: Add the heading and instructions

```html
<body>
  <main>
    <h1>Feelings Thermometer</h1>
    <p>An optional self-description, not a test. You define what the numbers mean. No level is a success or failure, and you do not have to explain or share.</p>
```

This is the visible part of the page. The opening paragraph tells the person, in plain words, that the tool is optional and they can stop.

### Step 4: Add the controls

```html
    <section class="panel" aria-label="Unsaved check-in">
      <label for="meaning">Optional meaning of your scale (fictional labels in the workshop)</label>
      <input id="meaning" type="text" maxlength="160" value="1 = less comfortable; 5 = more comfortable" autocomplete="off">
      <div class="levels" role="group" aria-label="Optional rating from 1 to 5">
        <button type="button" class="level" aria-pressed="false">1</button>
        <button type="button" class="level" aria-pressed="false">2</button>
        <button type="button" class="level" aria-pressed="false">3</button>
        <button type="button" class="level" aria-pressed="false">4</button>
        <button type="button" class="level" aria-pressed="false">5</button>
      </div>
      <button id="pass" type="button">Pass / clear / stop</button>
      <p id="status" role="status" aria-live="polite">No rating selected. You can pass.</p>
    </section>
    <p>Nothing is saved or sent by this page; reload clears interactions. No automatic interpretation or action. Educational support, not diagnosis or treatment. Paper or no record is an alternative.</p>
    <p>If you prefer a weather metaphor, the existing Weather Inside app tool is at <code>/free-tools/weather-inside</code>. Check that app's current privacy behavior before use; it is separate from this offline page.</p>
  </main>
```

The text box lets the person define what the numbers mean. The five number buttons start with `aria-pressed="false"`, which tells assistive technology they are toggle buttons that are not selected yet.

### Step 5: Start the behavior (JavaScript): find the page parts

```html
  <script>
    (function () {
      var levels = document.querySelectorAll('.level');
      var status = document.getElementById('status');
```

Finds all five level buttons and the message line.

### Step 6: Clear all selections

```html
      function clear() {
        levels.forEach(function (button) { button.setAttribute('aria-pressed', 'false'); });
      }
```

Sets every level back to not selected.

### Step 7: Choose a level

```html
      levels.forEach(function (button) {
        button.addEventListener('click', function () {
          clear();
          button.setAttribute('aria-pressed', 'true');
          status.textContent = 'You selected ' + button.textContent + '. Only you define its meaning. You can change, clear, or stop.';
        });
      });
```

When a number is clicked, clear the others, mark this one selected, and say only the person defines its meaning.

### Step 8: "Pass / clear / stop" button

```html
      document.getElementById('pass').addEventListener('click', function () {
        clear();
        document.getElementById('meaning').value = '';
        status.textContent = 'Passed. Rating and scale text cleared; no explanation needed.';
      });
    })();
```

Clears the rating **and** the scale text. Nothing was ever saved.

### Step 9: Close the file

```html
  </script>
</body>
</html>
```

Type the final closing tags. Every tag you opened (`<script>`, `<body>`, `<html>`) is now closed. **Save** the file, then go to **Test it**.

### Test it

Save, then open or refresh the file in the browser.

1. Type fictional scale words, choose 3, then change to 4.
2. Click **Pass / clear / stop**: the rating and scale text both clear.
3. Choose a number again, then reload the page: everything is gone because nothing is saved.

**Safety line to say on camera:** "Optional and unsaved. No number is good or bad, and nothing interprets it for you."

---

## 4. Visual countdown timer

**File name:** `visual-timer.html`

**What it does:** A silent countdown the person sets, pauses, or stops.

Create a new file and save it as `visual-timer.html` before typing.

### Step 1: Start the page

```html
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <meta http-equiv="Content-Security-Policy" content="default-src 'none'; style-src 'unsafe-inline'; script-src 'unsafe-inline'; base-uri 'none'; form-action 'none'">
  <title>Visual Countdown - offline demo</title>
```

Type the opening lines. `<!doctype html>` tells the browser this is a web page. `charset` makes letters display correctly, and `viewport` makes it fit phones. The long `Content-Security-Policy` line is your privacy lock: it blocks the page from loading or sending anything over the internet. Type it exactly, including every quote mark and semicolon. The `<title>` is the text shown on the browser tab.

### Step 2: Add the look (CSS)

```html
  <style>
    :root { color-scheme: light; font-family: system-ui, sans-serif; color: #172033; background: #f5f8fc; }
    body { margin: 0; padding: 1.25rem; }
    main { max-width: 46rem; margin: auto; }
    .panel { padding: 1rem; border: 1px solid #ccd6e2; border-radius: 1rem; background: white; }
    label { display: block; margin: .5rem 0; }
    input, button { box-sizing: border-box; min-height: 2.75rem; max-width: 100%; padding: .6rem; margin: .3rem; font: inherit; }
    button { border: 2px solid #243b64; border-radius: .6rem; background: white; color: inherit; cursor: pointer; }
    :focus-visible { outline: 3px solid #c05621; outline-offset: 3px; }
    #remaining { display: block; font-size: 3rem; font-variant-numeric: tabular-nums; }
    progress { width: 100%; height: 2rem; accent-color: #496573; }
  </style>
</head>
```

Everything between `<style>` and `</style>` controls appearance only. You can change colors later; for now type it as shown. Key safety choices: `min-height: 2.75rem` makes buttons big enough to tap, and the `:focus-visible` outline shows keyboard users where they are.

### Step 3: Add the heading and instructions

```html
<body>
  <main>
    <h1>Visual Countdown</h1>
    <p>Choose time for your own activity. You may pause or stop. Time ending never removes access to breaks, communication, or help. No alarm, sound, or flashing.</p>
```

This is the visible part of the page. The opening paragraph tells the person, in plain words, that the tool is optional and they can stop.

### Step 4: Add the controls

```html
    <section class="panel" aria-label="Optional timer">
      <label for="seconds">Duration in seconds (10-3600)</label>
      <input id="seconds" type="number" min="10" max="3600" step="1" value="60">
      <output id="remaining" role="timer" aria-live="off" aria-label="Time remaining">1:00</output>
      <label for="progress">Time remaining</label>
      <progress id="progress" max="60" value="60"></progress>
      <button id="start" type="button">Start / resume</button>
      <button id="pause" type="button" disabled>Pause</button>
      <button id="stop" type="button">Stop / pass</button>
      <p id="status" role="status" aria-live="polite">Ready. Start only if wanted.</p>
    </section>
    <p>Nothing is saved or sent. Background tabs may delay display updates; this is not a precision or safety timer. Educational support, not treatment. A clock or no timer is an alternative.</p>
  </main>
```

The number box accepts 10 to 3600 seconds. `<output role="timer">` shows the time left; `aria-live="off"` stops screen readers from announcing every second. The `<progress>` bar is the visual. Pause starts `disabled` because nothing is running yet.

### Step 5: Start the behavior (JavaScript): find the page parts

```html
  <script>
    (function () {
      var seconds = document.getElementById('seconds');
      var remaining = document.getElementById('remaining');
      var progress = document.getElementById('progress');
      var status = document.getElementById('status');
      var start = document.getElementById('start');
      var pause = document.getElementById('pause');
      var timer = null;
      var left = null;
      var deadline = 0;
```

Finds the controls. `timer` remembers the running clock, `left` is time remaining, and `deadline` is the clock time it should end.

### Step 6: Show the time

```html
      function draw() {
        var count = Math.ceil(left / 1000);
        remaining.textContent = Math.floor(count / 60) + ':' + String(count % 60).padStart(2, '0');
        progress.value = left / 1000;
      }
```

Turns milliseconds into minutes:seconds and updates the bar. `padStart(2, '0')` shows 1:05 instead of 1:5.

### Step 7: Stop the clock and reset buttons

```html
      function release() {
        window.clearInterval(timer);
        timer = null;
        start.disabled = false;
        pause.disabled = true;
      }
```

Stops the repeating timer and re-enables Start.

### Step 8: Count down

```html
      function tick() {
        left = Math.max(0, deadline - Date.now());
        draw();
        if (left === 0) {
          release();
          left = null;
          seconds.disabled = false;
          status.textContent = 'Time finished. You choose what happens next; support is still available.';
        }
      }
```

Runs four times a second. It measures time against the real clock, so it stays accurate. At zero it shows a calm message; there is no sound or alarm.

### Step 9: "Start / resume" button

```html
      start.addEventListener('click', function () {
        if (timer !== null) return;
        if (left === null) {
          var duration = Number(seconds.value);
          if (!Number.isInteger(duration) || duration < 10 || duration > 3600) {
            status.textContent = 'Enter a whole number from 10 to 3600 seconds, or pass.';
            seconds.focus();
            return;
          }
          left = duration * 1000;
          progress.max = duration;
        }
        deadline = Date.now() + left;
        seconds.disabled = true;
        start.disabled = true;
        pause.disabled = false;
        status.textContent = 'Timer running. Pause or stop whenever you want.';
        draw();
        timer = window.setInterval(tick, 250);
      });
```

On a fresh start it checks the number is a whole number from 10 to 3600 and gives a gentle message if not. On resume it continues from the time left.

### Step 10: "Pause" button

```html
      pause.addEventListener('click', function () {
        if (timer === null) return;
        tick();
        if (timer === null) return;
        release();
        status.textContent = 'Paused. Resume, stop, or leave.';
      });
```

Updates the time once, then stops the clock while keeping the time left.

### Step 11: "Stop / pass" button

```html
      document.getElementById('stop').addEventListener('click', function () {
        release();
        left = 0;
        draw();
        left = null;
        seconds.disabled = false;
        status.textContent = 'Stopped. No action is required.';
      });
    })();
```

Stops and resets. No action is required.

### Step 12: Close the file

```html
  </script>
</body>
</html>
```

Type the final closing tags. Every tag you opened (`<script>`, `<body>`, `<html>`) is now closed. **Save** the file, then go to **Test it**.

### Test it

Save, then open or refresh the file in the browser.

1. Type 5 and click Start: you should see the gentle error message.
2. Set 30, click **Start**, then **Pause**, then **Start / resume**: it continues from where it paused.
3. Click **Stop / pass**.
4. Set 10 and let it finish: only a calm message appears, with no sound or flashing.

**Safety line to say on camera:** "When time ends, nothing is taken away. Support is still available."

---

## 5. Breathing pacer

**File name:** `breathing-pacer.html`

**What it does:** An optional one-minute pacing circle with a static, no-motion alternative.

Create a new file and save it as `breathing-pacer.html` before typing.

### Step 1: Start the page

```html
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <meta http-equiv="Content-Security-Policy" content="default-src 'none'; style-src 'unsafe-inline'; script-src 'unsafe-inline'; base-uri 'none'; form-action 'none'">
  <title>Breathing Pacer - offline demo</title>
```

Type the opening lines. `<!doctype html>` tells the browser this is a web page. `charset` makes letters display correctly, and `viewport` makes it fit phones. The long `Content-Security-Policy` line is your privacy lock: it blocks the page from loading or sending anything over the internet. Type it exactly, including every quote mark and semicolon. The `<title>` is the text shown on the browser tab.

### Step 2: Add the look (CSS)

```html
  <style>
    :root { color-scheme: light; font-family: system-ui, sans-serif; color: #172033; background: #f5f8fc; }
    body { margin: 0; padding: 1.25rem; }
    main { max-width: 46rem; margin: auto; }
    .panel { padding: 1rem; border: 1px solid #ccd6e2; border-radius: 1rem; background: white; }
    label { display: flex; align-items: center; gap: .5rem; min-height: 2.75rem; }
    button { min-height: 2.75rem; margin: .35rem; padding: .6rem 1rem; border: 2px solid #243b64; border-radius: .6rem; background: white; color: inherit; font: inherit; cursor: pointer; }
    :focus-visible { outline: 3px solid #c05621; outline-offset: 3px; }
    .space { display: grid; place-items: center; height: 15rem; overflow: hidden; }
    #circle { width: 7rem; height: 7rem; border: 3px solid #496573; border-radius: 50%; background: #dbe8ed; transform: scale(1); transition: transform 4s linear; }
    #circle.expanded { transform: scale(1.7); }
    #circle.static { transition: none; transform: none; }
    #phase { font-size: 1.4rem; }
    @media (prefers-reduced-motion: reduce) { #circle { transition: none; transform: none; } }
  </style>
</head>
```

Everything between `<style>` and `</style>` controls appearance only. You can change colors later; for now type it as shown. Key safety choices: `min-height: 2.75rem` makes buttons big enough to tap, and the `:focus-visible` outline shows keyboard users where they are.

### Step 3: Add the heading and instructions

```html
<body>
  <main>
    <h1>Breathing Pacer</h1>
    <p>Only if wanted: follow the text or circle at a comfortable pace. Breathe naturally; no deep breaths or holding required. Stop if uncomfortable, or choose another kind of pause.</p>
```

This is the visible part of the page. The opening paragraph tells the person, in plain words, that the tool is optional and they can stop.

### Step 4: Add the controls

```html
    <section class="panel" aria-label="Optional breathing cue">
      <label><input id="static" type="checkbox"> Static circle and text cues (no animation)</label>
      <label><input id="minute" type="checkbox" checked> One-minute practice; otherwise continue until Stop</label>
      <div class="space" aria-hidden="true"><div id="circle"></div></div>
      <p id="phase" role="status" aria-live="polite">Ready. Start only if you want to.</p>
      <button id="start" type="button">Start</button>
      <button id="stop" type="button">Stop / pass</button>
    </section>
    <p>Silent, no flashing, no saved or sent interactions. Educational support, not treatment or a replacement for a plan. A plain pause card is an alternative.</p>
  </main>
```

Two checkboxes: a static (no animation) option and a one-minute limit, which is on by default. The circle is decorative (`aria-hidden`); the text line gives the same cue in words.

### Step 5: Start the behavior (JavaScript): find the page parts

```html
  <script>
    (function () {
      var circle = document.getElementById('circle');
      var phase = document.getElementById('phase');
      var staticMode = document.getElementById('static');
      var minute = document.getElementById('minute');
      var start = document.getElementById('start');
      var timer = null;
      var started = 0;
      var lastPhase = -1;
```

Finds the circle, message line, checkboxes, and Start button, and sets up the timer variables.

### Step 6: Respect reduced-motion settings

```html
      var media = window.matchMedia ? window.matchMedia('(prefers-reduced-motion: reduce)') : null;
      staticMode.checked = Boolean(media && media.matches);
      function setMotion() {
        circle.classList.toggle('static', staticMode.checked || Boolean(media && media.matches));
      }
      staticMode.addEventListener('change', setMotion);
      if (media && media.addEventListener) media.addEventListener('change', setMotion);
```

`matchMedia('(prefers-reduced-motion: reduce)')` checks whether the device asks for less motion. If so, Static is checked automatically.

### Step 7: Stop function

```html
      function stop(message) {
        window.clearInterval(timer);
        timer = null;
        circle.classList.add('static');
        circle.classList.remove('expanded');
        start.disabled = false;
        minute.disabled = false;
        phase.textContent = message;
      }
```

Stops the timer, returns the circle to still, and re-enables Start.

### Step 8: Pace the breath

```html
      function tick() {
        var elapsed = Date.now() - started;
        if (minute.checked && elapsed >= 60000) {
          stop('One-minute practice finished. Continue naturally, choose another support, or stop.');
          return;
        }
        var current = Math.floor(elapsed / 4000) % 2;
        if (current !== lastPhase) {
          lastPhase = current;
          circle.classList.toggle('expanded', current === 0);
          phase.textContent = current === 0 ? 'Breathe in if comfortable.' : 'Breathe out if comfortable.';
        }
      }
```

Every 4 seconds it switches between "Breathe in if comfortable" and "Breathe out if comfortable". After 60 seconds, if the one-minute box is checked, it stops.

### Step 9: "Start" and "Stop / pass" buttons

```html
      start.addEventListener('click', function () {
        if (timer !== null) return;
        setMotion();
        started = Date.now();
        lastPhase = -1;
        start.disabled = true;
        minute.disabled = true;
        tick();
        timer = window.setInterval(tick, 250);
      });
      document.getElementById('stop').addEventListener('click', function () {
        stop('Stopped. You can pass, leave, or start again.');
      });
      setMotion();
    })();
```

Start records the time and begins pacing. Stop ends it any time.

### Step 10: Close the file

```html
  </script>
</body>
</html>
```

Type the final closing tags. Every tag you opened (`<script>`, `<body>`, `<html>`) is now closed. **Save** the file, then go to **Test it**.

### Test it

Save, then open or refresh the file in the browser.

1. Click **Start** and watch the circle grow and shrink with the words.
2. Click **Stop / pass** partway through.
3. Check **Static** and start again: words change, the circle stays still.
4. Optional: turn on your computer's reduce-motion setting and reload; Static is checked automatically.

**Safety line to say on camera:** "Breathe naturally. No deep breaths or holding are required. Stop if it is uncomfortable."

---

## 6. Bubble pop

**File name:** `bubble-pop.html`

**What it does:** Pop-able bubble buttons with calming mode on and sound off by default.

Create a new file and save it as `bubble-pop.html` before typing.

### Step 1: Start the page

```html
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <meta http-equiv="Content-Security-Policy" content="default-src 'none'; style-src 'unsafe-inline'; script-src 'unsafe-inline'; base-uri 'none'; form-action 'none'">
  <title>Bubble Pop — offline demo</title>
```

Type the opening lines. `<!doctype html>` tells the browser this is a web page. `charset` makes letters display correctly, and `viewport` makes it fit phones. The long `Content-Security-Policy` line is your privacy lock: it blocks the page from loading or sending anything over the internet. Type it exactly, including every quote mark and semicolon. The `<title>` is the text shown on the browser tab.

### Step 2: Add the look (CSS)

```html
  <style>
    :root { color-scheme: light; font-family: system-ui, sans-serif; color: #172033; background: #f5f8fc; }
    body { margin: 0; padding: 1.25rem; }
    main { max-width: 46rem; margin: auto; }
    .panel { padding: 1rem; margin: 1rem 0; border: 1px solid #ccd6e2; border-radius: 1rem; background: white; }
    .bubbles { display: flex; min-height: 15rem; flex-wrap: wrap; justify-content: center; align-content: center; gap: 1rem; padding: 1rem; border-radius: .8rem; background: #edf5fa; }
    .bubble { width: 4.25rem; height: 4.25rem; border: 2px solid #397f91; border-radius: 50%; background: radial-gradient(circle at 30% 25%, #fff 0 8%, #a9e3e7 10% 55%, #77c8d0 80%); cursor: pointer; }
    .bubble:nth-child(3n) { background: radial-gradient(circle at 30% 25%, #fff 0 8%, #d2c8f3 10% 55%, #aa9bdf 80%); border-color: #67559d; }
    .bubble:nth-child(3n + 1) { background: radial-gradient(circle at 30% 25%, #fff 0 8%, #f8d7c0 10% 55%, #eeb590 80%); border-color: #a35b36; }
    .calming .bubble { background: #dbe8ed; border-color: #496573; }
    label { display: flex; align-items: center; gap: .5rem; min-height: 2.75rem; }
    input[type="range"] { min-height: 2.75rem; }
    button { min-height: 2.75rem; margin: .35rem .35rem .35rem 0; padding: .55rem .9rem; border: 2px solid #243b64; border-radius: .6rem; color: #172033; background: #fff; font: inherit; font-weight: 650; cursor: pointer; }
    button:focus-visible, input:focus-visible { outline: 3px solid #c05621; outline-offset: 3px; }
    #status { min-height: 2rem; }
    .muted { color: #45546a; }
    @media (prefers-reduced-motion: reduce) { *, *::before, *::after { scroll-behavior: auto !important; animation-duration: .01ms !important; transition-duration: .01ms !important; } }
  </style>
</head>
```

Everything between `<style>` and `</style>` controls appearance only. You can change colors later; for now type it as shown. Key safety choices: `min-height: 2.75rem` makes buttons big enough to tap, and the `:focus-visible` outline shows keyboard users where they are.

### Step 3: Add the heading and instructions

```html
<body>
  <main>
    <h1>Bubble Pop</h1>
    <p>Pop any bubbles you want. Or leave them all. No timer, score, flashing, or required finish. Sound is off until you choose it.</p>
```

This is the visible part of the page. The opening paragraph tells the person, in plain words, that the tool is optional and they can stop.

### Step 4: Add the controls

```html
    <section class="panel" aria-label="Bubble activity">
      <label><input id="calming" type="checkbox" checked> Calming mode (plain, muted bubbles)</label>
      <label><input id="sound" type="checkbox"> Optional short tone</label>
      <label for="volume">Tone volume</label>
      <input id="volume" type="range" min="0" max="100" value="20">
      <div id="bubbles" class="bubbles calming" aria-label="Bubbles to pop"></div>
      <p id="status" role="status" aria-live="polite">Choose a bubble, use Reset, or stop whenever you like.</p>
      <button id="reset" type="button">Reset bubbles</button>
      <button id="stop" type="button">Stop</button>
      <p class="muted">Nothing is saved or sent. This is an optional interaction, not a treatment or a test.</p>
    </section>
  </main>
```

Calming mode is `checked` by default; the sound box is not. The volume slider starts at 20. The empty `<div id="bubbles">` is filled by JavaScript.

### Step 5: Start the behavior (JavaScript): find the page parts

```html
  <script>
    (function () {
      var bubbles = document.getElementById('bubbles');
      var status = document.getElementById('status');
      var sound = document.getElementById('sound');
      var audio = null;
      var tone = null;
      var stopped = false;
      var soundSession = 0;
```

Finds the parts. `audio` and `tone` hold the optional sound; `stopped` and `soundSession` make sure Stop really silences everything.

### Step 6: Silence a tone

```html
      function stopTone() {
        if (tone) {
          tone.stop();
          tone = null;
        }
      }
```

Stops any tone currently playing.

### Step 7: Play an optional gentle tone

```html
      async function playTone() {
        if (!sound.checked || stopped) return;
        var session = soundSession;
        var AudioCtor = window.AudioContext || window.webkitAudioContext;
        if (!AudioCtor) {
          sound.checked = false;
          status.textContent = 'Sound is unavailable in this browser. You can continue silently or stop.';
          return;
        }
        try {
          audio = audio || new AudioCtor();
          if (audio.state === 'suspended') await audio.resume();
          if (!sound.checked || stopped || session !== soundSession) return;
          stopTone();
          tone = audio.createOscillator();
          var oscillator = tone;
          var gain = audio.createGain();
          var now = audio.currentTime;
          var level = Number(document.getElementById('volume').value) / 100 * 0.15;
          oscillator.frequency.value = 330;
          gain.gain.setValueAtTime(0, now);
          gain.gain.linearRampToValueAtTime(level, now + 0.03);
          gain.gain.linearRampToValueAtTime(0, now + 0.18);
          oscillator.connect(gain).connect(audio.destination);
          oscillator.onended = function () {
            oscillator.disconnect();
            gain.disconnect();
            if (tone === oscillator) tone = null;
          };
          oscillator.start(now);
          oscillator.stop(now + 0.2);
        } catch (error) {
          if (session !== soundSession) return;
          sound.checked = false;
          status.textContent = 'Sound could not play. Continue silently or stop. Browser message: ' + error.message;
        }
      }
```

Plays nothing unless the sound box is checked. Otherwise it makes a soft 330 Hz tone that fades in and out in a fifth of a second, at the chosen volume. If the browser has no sound support, it unchecks the box and says so.

### Step 8: Calming and sound checkboxes

```html
      document.getElementById('calming').addEventListener('change', function () {
        bubbles.classList.toggle('calming', this.checked);
      });
      sound.addEventListener('change', function () {
        soundSession += 1;
        if (!sound.checked) stopTone();
      });
```

Calming mode switches bubbles to one plain, muted color. Unchecking sound stops any tone immediately.

### Step 9: Make the bubbles

```html
      function addBubbles() {
        soundSession += 1;
        stopTone();
        stopped = false;
        bubbles.textContent = '';
        for (var i = 1; i <= 9; i += 1) {
          var bubble = document.createElement('button');
          bubble.type = 'button';
          bubble.className = 'bubble';
          bubble.setAttribute('aria-label', 'Pop bubble ' + i);
          bubble.addEventListener('click', function () {
```

Creates 9 real buttons, each labeled "Pop bubble 1", "Pop bubble 2", and so on, so keyboards and screen readers work. Popping removes the bubble and moves focus to a neighbor, so keyboard users are not lost.

### Step 10: "Reset" and "Stop" buttons

```html
            var next = this.nextElementSibling || this.previousElementSibling || document.getElementById('reset');
            this.remove();
            next.focus();
            status.textContent = 'Bubble popped. Choose another, reset, or stop.';
            playTone();
          });
          bubbles.appendChild(bubble);
        }
        status.textContent = 'Bubbles are ready. Choose any one, or stop.';
      }
      document.getElementById('reset').addEventListener('click', addBubbles);
      document.getElementById('stop').addEventListener('click', function () {
        soundSession += 1;
        stopped = true;
        stopTone();
        sound.checked = false;
        bubbles.textContent = '';
        status.textContent = 'Stopped. You can leave or reset whenever you want.';
      });
      addBubbles();
    })();
```

Reset makes new bubbles. Stop silences sound, turns the sound box off, and clears the bubbles. The last line, `addBubbles();`, fills the page on load.

### Step 11: Close the file

```html
  </script>
</body>
</html>
```

Type the final closing tags. Every tag you opened (`<script>`, `<body>`, `<html>`) is now closed. **Save** the file, then go to **Test it**.

### Test it

Save, then open or refresh the file in the browser.

1. Pop a few bubbles silently, with the mouse and with Tab + Enter.
2. Uncheck and recheck **Calming mode**.
3. Check the tone box, set a low volume, and pop a bubble.
4. Click **Stop**: the bubbles clear and the sound box is unchecked again.
5. Click **Reset bubbles**.

**Safety line to say on camera:** "No score, timer, or finish line. Leaving every bubble alone is fine."

---

## 7. First-then, token, and calm-down boards

**File name:** `boards.html`

**What it does:** Three editable boards in one page. Record as three short clips after building.

Create a new file and save it as `boards.html` before typing.

### Step 1: Start the page

```html
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <meta http-equiv="Content-Security-Policy" content="default-src 'none'; style-src 'unsafe-inline'; script-src 'unsafe-inline'; base-uri 'none'; form-action 'none'">
  <title>Person-Directed Boards - offline demo</title>
```

Type the opening lines. `<!doctype html>` tells the browser this is a web page. `charset` makes letters display correctly, and `viewport` makes it fit phones. The long `Content-Security-Policy` line is your privacy lock: it blocks the page from loading or sending anything over the internet. Type it exactly, including every quote mark and semicolon. The `<title>` is the text shown on the browser tab.

### Step 2: Add the look (CSS)

```html
  <style>
    :root { color-scheme: light; font-family: system-ui, sans-serif; color: #172033; background: #f5f8fc; }
    body { margin: 0; padding: 1.25rem; }
    main { max-width: 46rem; margin: auto; }
    .panel { padding: 1rem; border: 1px solid #ccd6e2; border-radius: 1rem; background: white; }
    label { display: block; font-weight: 650; margin: .75rem 0 .35rem; }
    textarea, select, input, button { box-sizing: border-box; min-height: 2.75rem; max-width: 100%; padding: .55rem; font: inherit; }
    textarea { width: 100%; min-height: 7rem; }
    button { margin: .35rem; border: 2px solid #243b64; border-radius: .6rem; color: inherit; background: white; cursor: pointer; }
    button[aria-pressed="true"] { background: #dbe8ed; }
    :focus-visible { outline: 3px solid #c05621; outline-offset: 3px; }
    #board { display: flex; flex-wrap: wrap; gap: .5rem; margin: 1rem 0; }
    #board button { flex: 1 1 10rem; min-height: 5rem; overflow-wrap: anywhere; }
    #tokens { font-size: 1.4rem; padding: .5rem; }
  </style>
</head>
```

Everything between `<style>` and `</style>` controls appearance only. You can change colors later; for now type it as shown. Key safety choices: `min-height: 2.75rem` makes buttons big enough to tap, and the `:focus-visible` outline shows keyboard users where they are.

### Step 3: Add the heading and instructions

```html
<body>
  <main>
    <h1>Person-Directed Boards</h1>
    <p>Co-plan only if wanted. Use fictional labels here. A board supports a plan; it never replaces one or requires someone to appear calm.</p>
    <p><strong>Breaks, food, water, communication, help, and other essential needs are always available. They are never earned with tokens or withheld until “then.”</strong></p>
```

This is the visible part of the page. The opening paragraph tells the person, in plain words, that the tool is optional and they can stop.

### Step 4: Add the controls

```html
    <section class="panel" aria-label="Editable boards">
      <label for="mode">Choose a board</label>
      <select id="mode">
        <option value="first">First-then plan</option>
        <option value="token">Self-chosen token board</option>
        <option value="calm">Calm-down choices</option>
      </select>
      <p>Switching boards loads fictional defaults and clears marks. Label edits apply when you choose “Use these labels / reset.”</p>
      <label id="labels-heading" for="labels">Two lines: first step, then step</label>
      <textarea id="labels" spellcheck="false">Choose a drawing idea
Try a color</textarea>
      <div id="token-settings" hidden>
        <label for="target">Self-chosen number of marks (1-10)</label>
        <input id="target" type="number" min="1" max="10" step="1" value="3">
      </div>
      <button id="apply" type="button">Use these labels / reset</button>
      <div id="board" role="group" aria-label="Your optional plan"></div>
      <div id="token-controls" hidden>
        <p id="tokens" aria-label="Marks"></p>
        <button id="add" type="button">Add my mark</button>
        <button id="undo" type="button">Undo my mark</button>
      </div>
      <button id="stop" type="button">Pass / stop / clear board</button>
      <p id="status" role="status" aria-live="polite">Ready. Use, change, or pass.</p>
    </section>
    <p>Editable labels and marks disappear on reload; nothing is saved or sent. Silent, no flashing. Non-clinical educational demo. Paper cards or no board are valid alternatives.</p>
  </main>
```

The menu chooses the board. The text box holds the labels. The number box (1-10) is `hidden` until the token board is chosen, and so are the Add/Undo mark buttons. The bold sentence above the controls is required: essential needs are never earned.

### Step 5: Start the behavior (JavaScript): find the page parts

```html
  <script>
    (function () {
      var mode = document.getElementById('mode');
      var labels = document.getElementById('labels');
      var board = document.getElementById('board');
      var status = document.getElementById('status');
      var tokenControls = document.getElementById('token-controls');
      var target = document.getElementById('target');
      var count = 0;
      var total = 3;
      var activeMode = null;
      var acknowledgment = '';
```

Finds the parts. `count` is marks added, `total` is the self-chosen goal, `activeMode` is the board showing.

### Step 6: Fictional starting labels

```html
      var defaults = {
        first: 'Choose a drawing idea\nTry a color',
        token: 'Practice my chosen shortcut\nChoose an optional celebration',
        calm: 'Take a pause\nAsk for help\nChoose a quieter space\nChoose something else'
      };
```

One default list for each board.

### Step 7: Show marks

```html
      function drawMarks() {
        document.getElementById('tokens').textContent = count + ' of ' + total + ' self-chosen marks';
        document.getElementById('add').disabled = count >= total;
        document.getElementById('undo').disabled = count === 0;
      }
```

Shows "2 of 3 self-chosen marks" and disables Add or Undo at the limits.

### Step 8: Clear the board

```html
      function clearBoard() {
        board.textContent = '';
        tokenControls.hidden = true;
        count = 0;
        activeMode = null;
        document.getElementById('tokens').textContent = '';
      }
```

Empties the board and hides the token controls.

### Step 9: Build the chosen board

```html
      function render() {
        clearBoard();
        var items = labels.value.split(/\r?\n/).map(function (item) { return item.trim(); }).filter(Boolean);
        if ((mode.value === 'calm' && !items.length) || (mode.value !== 'calm' && items.length !== 2)) {
          status.textContent = mode.value === 'calm' ? 'Add at least one choice, or pass.' : 'Enter exactly two nonempty lines, or pass.';
          return;
        }
        total = Number(target.value);
        if (mode.value === 'token' && (!Number.isInteger(total) || total < 1 || total > 10)) {
          status.textContent = 'Choose a whole number from 1 to 10 marks, or pass.';
          return;
        }
        activeMode = mode.value;
        if (activeMode === 'token') {
          var plan = document.createElement('p');
          plan.textContent = 'My optional goal: ' + items[0] + '. My optional acknowledgment: ' + items[1] + '. Essential needs never depend on marks.';
          board.appendChild(plan);
          acknowledgment = items[1];
          tokenControls.hidden = false;
          drawMarks();
        } else {
          items.forEach(function (text, index) {
            var button = document.createElement('button');
            button.type = 'button';
            button.textContent = (activeMode === 'first' ? (index === 0 ? 'First: ' : 'Then: ') : '') + text;
            button.setAttribute('aria-pressed', 'false');
            button.addEventListener('click', function () {
              board.querySelectorAll('button').forEach(function (item) { item.setAttribute('aria-pressed', 'false'); });
              button.setAttribute('aria-pressed', 'true');
              status.textContent = 'You chose ' + text + '. Change the plan or stop whenever you want.';
            });
            board.appendChild(button);
          });
        }
        status.textContent = 'Board ready. You choose how to use it; pass or stop any time.';
      }
```

Checks the labels: first-then and token need exactly two lines; calm-down needs at least one. It uses `textContent`, never `innerHTML`, so typed text cannot run as code. Token boards show a plan sentence; the other boards make one selectable button per line.

### Step 10: Switch boards and apply labels

```html
      mode.addEventListener('change', function () {
        labels.value = defaults[mode.value];
        document.getElementById('labels-heading').textContent = mode.value === 'calm' ? 'One optional support per line' : mode.value === 'token' ? 'Two lines: optional goal, optional acknowledgment' : 'Two lines: first step, then step';
        document.getElementById('token-settings').hidden = mode.value !== 'token';
        render();
      });
      document.getElementById('apply').addEventListener('click', render);
```

Choosing a board loads its fictional labels and updates the instructions. "Use these labels / reset" rebuilds with your edits.

### Step 11: "Add my mark"

```html
      document.getElementById('add').addEventListener('click', function () {
        if (activeMode !== 'token' || count >= total) return;
        count += 1;
        drawMarks();
        status.textContent = count === total ? 'Your chosen marks are complete. Optional acknowledgment: ' + acknowledgment + '. You may also pass.' : 'Mark added by you. Continue, change, or stop.';
      });
```

Adds one mark. When the self-chosen number is reached, it shows the optional acknowledgment.

### Step 12: "Undo my mark"

```html
      document.getElementById('undo').addEventListener('click', function () {
        if (activeMode !== 'token' || count === 0) return;
        count -= 1;
        drawMarks();
        status.textContent = 'Your mark was undone by you. No support is removed.';
      });
```

Removes one mark. No support is removed.

### Step 13: "Pass / stop / clear board"

```html
      document.getElementById('stop').addEventListener('click', function () {
        clearBoard();
        status.textContent = 'Stopped. Board and marks cleared. No action is required.';
      });
      render();
    })();
```

Clears everything. The final `render();` draws the first board when the page opens.

### Step 14: Close the file

```html
  </script>
</body>
</html>
```

Type the final closing tags. Every tag you opened (`<script>`, `<body>`, `<html>`) is now closed. **Save** the file, then go to **Test it**.

### Test it

Save, then open or refresh the file in the browser.

1. **First-then:** edit both lines, click **Use these labels / reset**, select one, then Pass.
2. **Token:** choose 3 marks, Add, Undo, then Add until complete; the acknowledgment appears. Pass to clear.
3. **Calm-down:** edit the choices, select one, then Pass.
4. Type only one line on first-then and apply: you should see "Enter exactly two nonempty lines".

**Safety line to say on camera:** ""Then" is a plan, not withheld access. Essential needs never depend on marks."

---

## 8. Menu page (`index.html`)

**File name:** `index.html`

**What it does:** Links all seven tools. Build it last.

Create a new file and save it as `index.html` before typing.

### Step 1: Start the page

```html
<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <meta http-equiv="Content-Security-Policy" content="default-src 'none'; style-src 'unsafe-inline'; script-src 'unsafe-inline'; base-uri 'none'; form-action 'none'">
  <title>Tech for Self-Regulation - offline tool library</title>
```

Type the opening lines. `<!doctype html>` tells the browser this is a web page. `charset` makes letters display correctly, and `viewport` makes it fit phones. The long `Content-Security-Policy` line is your privacy lock: it blocks the page from loading or sending anything over the internet. Type it exactly, including every quote mark and semicolon. The `<title>` is the text shown on the browser tab.

### Step 2: Add the look (CSS)

```html
  <style>
    :root { color-scheme: light; font-family: system-ui, sans-serif; color: #172033; background: #f5f8fc; }
    body { margin: 0; padding: 1.25rem; }
    main { max-width: 46rem; margin: auto; }
    nav { display: grid; gap: .75rem; }
    a { display: block; box-sizing: border-box; min-height: 2.75rem; padding: .8rem; border: 2px solid #243b64; border-radius: .6rem; color: #172033; background: white; }
    a:focus-visible { outline: 3px solid #c05621; outline-offset: 3px; }
  </style>
</head>
```

Everything between `<style>` and `</style>` controls appearance only. You can change colors later; for now type it as shown. Key safety choices: `min-height: 2.75rem` makes buttons big enough to tap, and the `:focus-visible` outline shows keyboard users where they are.

### Step 3: Add the heading and instructions

```html
<body>
  <main>
    <h1>Tech for Self-Regulation: Tools for You and the People You Support.</h1>
    <p>Offline workshop prototypes. Choose only if wanted; pass, stop, or close the tab any time. Use fictional data. Obtain consent and ongoing assent before offering a tool to someone else.</p>
```

This is the visible part of the page. The opening paragraph tells the person, in plain words, that the tool is optional and they can stop.

### Step 4: Add the links

```html
    <nav aria-label="Choose an optional tool">
      <a href="choice-spinner.html">Coping-choice spinner: select a wheel or edit your own</a>
      <a href="bubble-pop.html">Bubble pop: silent by default, optional tone and calming mode</a>
      <a href="perspective-taking-spinner.html">Perspective-taking prompts: curiosity, not mind-reading</a>
      <a href="breathing-pacer.html">Breathing pacer: optional one-minute pause, static alternative</a>
      <a href="visual-timer.html">Visual countdown: choose, pause, or stop your time</a>
      <a href="feelings-thermometer.html">Feelings thermometer: optional, unsaved self-description</a>
      <a href="boards.html">Editable first-then, token, and calm-down choice boards</a>
    </nav>
```

Each `<a href="...">` opens one tool file. File names must match exactly, including dashes and `.html`.

### Step 5: Add the notes and close the file

```html
    <p>Prefer Weather Inside? The existing app tool is at <code>/free-tools/weather-inside</code>. It is separate from these offline pages; check its current privacy behavior before use.</p>
    <p>No accounts, network requests, cookies, analytics, or saved interactions in these demos. Edits disappear on reload. Hosting/browser software can have its own logging. Sound off by default, no flashing. A paper alternative is always valid.</p>
    <p>Non-clinical educational examples, not validated treatments. A tool supports a person-directed plan; it does not replace one. Never withhold breaks or essential needs, infer emotions, monitor responses, or require appearing calm.</p>
  </main>
</body>
</html>
```

Points to Weather Inside and repeats the privacy and safety promises. Then close `<main>`, `<body>`, and `<html>`. Save.

### Test it

Save, then open or refresh the file in the browser.

1. Open `index.html` and click every link. Use the browser Back button to return.
2. If a link shows "file not found", compare the file name to the link text letter by letter.

**Safety line to say on camera:** "A tool supports a person-directed plan; it does not replace one."

---

## Final review checklist (record once at the end)

For every file:
- [ ] Works with only the keyboard (Tab, Shift+Tab, Enter, Space).
- [ ] Still readable at 200% browser zoom (Ctrl/Cmd and +).
- [ ] Press Ctrl/Cmd+F in the editor and search for `fetch`, `localStorage`, and `innerHTML`. None should appear.
- [ ] Pass or Stop works. Nothing flashes. No sound plays unless chosen.
- [ ] Reloading the page clears everything.
- [ ] Labels are fictional. Before offering a tool to another person, get appropriate consent and ongoing assent.

**Optional AI segment:** If you ask Copilot or ChatGPT to write a tool, run its output through this same checklist. AI-written code is not automatically safe or correct, and never paste client information into an AI tool.
