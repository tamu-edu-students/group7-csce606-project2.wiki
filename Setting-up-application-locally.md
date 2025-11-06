<html>
<body>
<!--StartFragment--><html><head></head><body>



# ⚙️ **Setting Up the Bulletin Application Locally**

This guide walks you through setting up the **Bulletin** Rails application on your local machine for development and testing.

---

## 🧩 **1. Prerequisites**

Before starting, ensure you have the following installed:

| Tool               | Recommended Version | Notes                                |
| ------------------ | ------------------- | ------------------------------------ |
| **Ruby**           | 3.2.2 or higher     | Check with `ruby -v`                 |
| **Rails**          | 7.x                 | Check with `rails -v`                |
| **Bundler**        | 2.x                 | Run `gem install bundler` if missing |
| **SQLite3**        | Latest              | Used for development & testing       |
| **Git**            | Latest              | For version control                  |
| **Node.js + Yarn** | Latest              | For JavaScript asset building        |

---

## 🧰 **2. Clone the Repository**

```bash
git clone https://github.com/tamu-edu-students/group7-csce606-project2.git
cd group7-csce606-project2
```

---

## 📦 **3. Install Dependencies**

Install Ruby gems and JavaScript packages:

```bash
bundle install
```

---

## 🧱 **4. Set Up the Database**

The app uses **SQLite3** for local development and testing.

Run the following commands to create and migrate the database:

```bash
bin/rails db:create db:migrate
```

---

## 🔐 **5. Configure Environment Variables**

You’ll need to create a `.env` file (or use your preferred credentials manager) to store API keys and secrets.

Create a file at the root of your project:

```bash
touch .env
```

Add the following environment variables:

```env
# General Rails settings
RAILS_ENV=development

# SendGrid API Key (for email notifications)
SENDGRID_API_KEY=<your_sendgrid_api_key>
```



Note: Contact Saswat Mishra (saswat.mishra@tamu.edu) if you want to use the SendGrid API key the team generated.
---

## 🧪 **6. Run Tests (To check coverage)**

You can verify the setup using the test suite.

Run **RSpec** unit tests:

```bash
bundle exec rspec
```

Run **Cucumber** feature tests:

```bash
bundle exec cucumber
```

Check **code coverage** (from both RSpec + Cucumber):

On WSL
```bash
xdg-open coverage/index.html
```

---

## 🚀 **7. Start the Application**

Launch the Rails server locally:

```bash
bin/rails server
```

Then visit the app in your browser at:

👉 [http://localhost:3000/](http://localhost:3000)

---

## 📨 **8. SendGrid Setup Notes**

If you haven’t created a SendGrid account:

1. Go to [https://sendgrid.com/](https://sendgrid.com)
2. Create a free account and verify your email.
3. Navigate to **Settings → API Keys → Create API Key**.
4. Copy the API key and paste it into your `.env` file under `SENDGRID_API_KEY`.
5. In development, SendGrid runs in sandbox mode — emails are not actually sent but logged for verification.

---

## 🧹 **9. Common Setup Issues**

| Issue                       | Fix                                                       |
| --------------------------- | --------------------------------------------------------- |
| `sqlite3.h not found`       | Install with `sudo apt-get install libsqlite3-dev`        |
| `Webpacker or Yarn errors`  | Run `yarn install --check-files`                          |
| `Devise missing secret key` | Generate one: `bundle exec rake secret`                   |
| `Mail not sending`          | Verify `SENDGRID_API_KEY` is set and restart Rails server |

---

## ✅ **10. Verification**

After setup, confirm:

* You can sign up and log in.
* You can create and view bulletin posts.
* Emails (Devise confirmations or notifications) log successfully via SendGrid in development mode.
* RSpec and Cucumber tests pass.

---
