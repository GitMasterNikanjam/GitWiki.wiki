Here's a **complete step-by-step explanation** of how to use **Git credentials** in Ubuntu to **avoid entering your GitHub username and password (or token) every time**, even for submodules.

---

## ✅ Goal:
Use Git over **HTTPS**, and **store your credentials permanently**, so Git won’t ask every time you pull, push, or update submodules.

---

## 🔧 Step-by-Step Guide to Use Credentials with Git

---

### 🔹 Step 1: Create a Personal Access Token (PAT) from GitHub

> Passwords no longer work with GitHub over HTTPS — you must use a **Personal Access Token (PAT)**.

1. Go to [[GitHub PAT Settings](https://github.com/settings/tokens)](https://github.com/settings/tokens)
2. Click **“Generate new token (classic)”**
3. Choose scopes like:
   - ✅ `repo` (for access to private repositories)
4. Click **“Generate token”**
5. **Copy the token** — you won’t see it again!

---

### 🔹 Step 2: Tell Git to store your credentials permanently

In your terminal, run:

```bash
git config --global credential.helper store
```

> This saves your credentials **in plain text** inside this file:
> ```~/.git-credentials```

This means Git will **never ask again**, even for submodules.

---

### 🔹 Step 3: Clone your private repository using HTTPS

Run this command and enter your **GitHub username** and **your PAT as the password** when prompted:

```bash
git clone --recurse-submodules https://github.com/your-username/your-private-repo.git
```

Example:

```bash
git clone --recurse-submodules https://github.com/faraz/my-private-repo.git
```

When Git asks:

- **Username:** → `faraz`
- **Password:** → *(paste your Personal Access Token)*

After this, Git will save these credentials, and you won’t be asked again.

---

### 🔹 Step 4: Use the repository

Now you can do:

```bash
git pull
git push
git submodule update --init --recursive
```

And Git won’t ask for username/password again.

---

### 🧪 Optional: Check saved credentials

Run:

```bash
cat ~/.git-credentials
```

You’ll see something like:

```
https://faraz:ghp_abcdefg1234567890@github.com
```

---

### ⚠️ Security Note:
- This method saves credentials in **plain text**.
- Use it **only on your personal or secured machine**.
- To remove credentials later:

```bash
git config --global --unset credential.helper
rm ~/.git-credentials
```

------------------------

<html><head></head><body><p>Great! If you don’t want to <strong>store your credentials permanently</strong>, but you want Git to <strong>remember them for a while</strong>, you can set a <strong>timeout</strong> using Git's <strong>credential cache helper</strong>.</p>
<hr>
<h2>✅ To set a timeout for Git credentials (temporarily in memory):</h2>
<h3>🔹 Step 1: Use the <strong>credential cache</strong> helper</h3>
<pre><code class="language-bash">git config --global credential.helper cache
</code></pre>
<p>This enables Git to <strong>cache your credentials in memory</strong>.</p>
<p>By default, it keeps them for <strong>15 minutes</strong>.</p>
<hr>
<h3>🔹 Step 2: Set a custom timeout (in seconds)</h3>
<p>For example, to cache credentials for <strong>1 hour (3600 seconds)</strong>:</p>
<pre><code class="language-bash">git config --global credential.helper 'cache --timeout=3600'
</code></pre>
<p>You can change the timeout to any number of seconds.</p>

Time | Value
-- | --
15 minutes | 900
1 hour | 3600
24 hours | 86400


<hr>
<h2>❗ Can we set it to <strong>never expire</strong>?</h2>
<p>Not directly with <code inline="">cache</code>. The <code inline="">cache</code> method only stores credentials <strong>in memory</strong>, so the system <strong>forgets them after a while or on reboot</strong>.</p>
<p>If you want credentials to <strong>never expire</strong>, use:</p>
<pre><code class="language-bash">git config --global credential.helper store
</code></pre>
<blockquote>
<p>This saves the credentials permanently in <code inline="">~/.git-credentials</code>.</p>
</blockquote>
<hr>
<h2>🔍 Check your current Git credential helper:</h2>
<pre><code class="language-bash">git config --global credential.helper
</code></pre>
<hr>
<p>Would you like to use the <strong>secure temporary cache</strong> or the <strong>permanent storage</strong> method? I can guide you further depending on your choice.</p></body></html>