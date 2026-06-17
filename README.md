# 🚀 NetFast SaaS Boilerplate (ASP.NET Core / .NET 8)

A production-ready, ultra-fast SaaS Boilerplate for C# .NET developers. Launch your SaaS project in hours instead of weeks. Built with a modern, high-performance tech stack and clean architectural patterns.

---

## 💡 Why NetFast?

Building a SaaS product from scratch takes 40 to 80 hours of redundant engineering time:
* Integrating authentication and user role management.
* Wiring up subscription payments with Stripe.
* Styling a modern, responsive landing page and admin dashboard.
* Configuring secure transactional mailers.
* Writing database migration pipelines.

**NetFast provides all of this out-of-the-box**, allowing you to focus on your core business logic.

---

## 🛠️ The Tech Stack

* **Core Framework:** ASP.NET Core 8.0 (Razor Pages & MVC).
* **Styling & UI:** Tailwind CSS (configured with standard dark/light theme templates).
* **Database & ORM:** PostgreSQL / MS SQL Server supported via Entity Framework Core (EF Core).
* **Authentication:** ASP.NET Core Identity with pre-built flows for registration, login, email verification, and password resets.
* **Payments:** Stripe Integration (pre-configured checkout sessions, billing portals, and webhook handlers for automatic subscription provisioning).
* **Transactional Emails:** Built-in SMTP Mailer service with beautiful, premium dark-mode email HTML templates (Welcome Email + Password Reset).
* **AI Integration Starter:** Pre-wired Semantic Kernel / OpenAI client service layer to kickstart your AI SaaS features.

---

## 📂 Project Structure (Preview)

Here is how the project is organized to maintain clean separation of concerns:

```
NetFast.Web/
├── Controllers/         # API Controllers for Stripe webhooks and JSON endpoints
├── Data/                # ApplicationDbContext, Identity migrations, and seeding scripts
├── EmailTemplates/      # Premium Dark-Theme HTML layouts for emails
├── Pages/               # Razor Pages (Landing, Auth, User Dashboard, Admin Dashboard)
├── Services/            # Business Logic (EmailService, StripeService, OpenAiService)
├── wwwroot/             # Compiled Tailwind CSS, JS, and image assets
├── appsettings.json     # Configuration file template
├── package.json         # Tailwind CSS dependency tracker
└── tailwind.config.js   # Custom Tailwind design system tokens
```

---

## ⚙️ Easy Configuration

Setting up your SaaS environment takes less than 3 minutes inside `appsettings.json`:

```json
{
  "ConnectionStrings": {
    "DefaultConnection": "Host=localhost;Database=NetFastDb;Username=postgres;Password=YOUR_PASSWORD;"
  },
  "Stripe": {
    "PublishableKey": "pk_test_...",
    "SecretKey": "sk_test_...",
    "WebhookSecret": "whsec_..."
  },
  "Smtp": {
    "Host": "smtp.resend.com",
    "Port": 587,
    "Username": "resend",
    "Password": "YOUR_SMTP_PASSWORD",
    "FromEmail": "noreply@yoursaas.com"
  },
  "OpenAi": {
    "ApiKey": "sk-proj-..."
  }
}
```

---

## 🔒 Get Full Production Access

This repository contains the configuration structure and design files to showcase the architecture of NetFast. 

To download the **Full Production-Ready Source Code, Assets, Databases, and Step-by-Step Deployment Guide**, purchase the template:

👉 **[Purchase NetFast SaaS Boilerplate on Gumroad](https://nusser6.gumroad.com/l/xulbff)**

*Includes lifetime updates, commercial use license, and clean, un-obfuscated C# source code.*
