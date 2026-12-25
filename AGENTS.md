# AGENTS.md

This file provides guidance to AI Agents when working with code in this repository.

## Project Overview

A .NET 10 Razor Pages App with ServiceStack APIs, Vue components for interactive UI, Tailwind CSS and ASP.NET Core Identity. OrmLite is used for application data. Entity Framework is only for ASP.NET Core Identity tables.

## Skills

Read the skill for the task before starting it, even if your tools don't load skills automatically:

| Task | Skill |
|---|---|
| Add or change database tables, migrations, CRUD or query APIs | [autoquery](.claude/skills/autoquery/SKILL.md) |
| Create, protect, call or test any other API | [servicestack-api](.claude/skills/servicestack-api/SKILL.md) |
| Send emails, or run slow, retryable or scheduled work | [servicestack-jobs](.claude/skills/servicestack-jobs/SKILL.md) |
| Accept, store and serve uploaded files | [servicestack-uploads](.claude/skills/servicestack-uploads/SKILL.md) |
| Load data, submit forms and require auth in Razor Pages | [servicestack-razor](.claude/skills/servicestack-razor/SKILL.md) |
| Load or save data, forms and grids in interactive Vue components | [servicestack-vue](.claude/skills/servicestack-vue/SKILL.md) |

## Rules

- Never edit `MyApp/wwwroot/mjs/dtos.mjs`. It's generated from the C# DTOs when the App starts
- `client.api()` never throws. Check `api.succeeded` or `api.error` instead of using `try/catch`
- Use AutoQuery for CRUD and queries. Only write a Service for what it can't do
- APIs without an auth attribute, like `[ValidateHasRole]`, are public
- Never edit a migration that others may have run. Add a new one

## Common Commands

```bash
cd MyApp && npm install                # Install JS dependencies and create the database
cd MyApp && dotnet watch               # Start the App at https://localhost:5001
cd MyApp && npm run ui:dev             # Rebuild Tailwind CSS when files change
cd MyApp && npm run migrate            # Run new migrations (OrmLite and EF Core)
cd MyApp && npm run revert:last        # Revert the last OrmLite migration, deleting its data
dotnet test MyApp.Tests                # Tests
```

- New Tailwind classes only work after rebuilding the CSS with `npm run ui:dev` or `npm run ui:build`
- If .NET can't configure HTTPS, run `dotnet dev-certs https`

## Project Structure

- `MyApp/Pages/`: Razor Pages. `Secure/` needs users to be signed in
- `MyApp/wwwroot/pages/`: Vue components for pages
- `MyApp/wwwroot/mjs/`: `app.mjs`, shared Vue components and generated `dtos.mjs`
- `MyApp/Configure.*.cs`: App configuration, one file per feature
- `MyApp/Migrations/`: OrmLite migrations, and EF Core migrations for Identity
- `MyApp.ServiceModel/`: C# data models and Request/Response DTOs
- `MyApp.ServiceInterface/`: Service implementations

## Vue Components

Interactive UI uses Vue components, which are JavaScript modules without a build step, so changes only need a page refresh. Export the component as the default and add it to a page with its path in `wwwroot`:

```html
<div data-component="pages/Bookings.mjs"></div>
```

See [Bookings.cshtml](MyApp/Pages/Secure/Bookings.cshtml) and [Bookings.mjs](MyApp/wwwroot/pages/Bookings.mjs). Import DTOs from `dtos.mjs`, not `@/lib/dtos`.

## Development Users

Created with a new database, all with the password `p@55wOrd`:

| User | Roles |
|---|---|
| `admin@email.com` | Admin, Manager, Employee |
| `manager@email.com` | Manager, Employee |
| `employee@email.com` | Employee |
| `test@email.com` | None |
