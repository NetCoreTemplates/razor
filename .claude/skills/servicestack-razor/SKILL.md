---
name: servicestack-razor
description: Add or change ASP.NET Core Razor Pages that call ServiceStack APIs. Use when a .cshtml page needs to load data, submit a form, show API errors or require users to be signed in.
---

# ServiceStack Razor Pages

`AGENTS.md` has the rules for this project. Follow it where it differs from this skill.

| Need | Use |
|---|---|
| Show data | `Gateway` in the page, below |
| Simple form | A `PageModel`, below |
| CRUD screens, grids or anything interactive | A Vue component, with the `servicestack-vue` skill |

The examples use the Bookings APIs, which not every project has.

## Show data

Pages that inherit `ServiceStack.Mvc.RazorPage`, the default in `_ViewImports.cshtml`, have a `Gateway` to call APIs with:

```html
@page "/latest-bookings"
@{
    ViewData["Title"] = "Latest Bookings";
    var api = await Gateway.ApiAsync(new QueryBookings { OrderByDesc = "Id", Take = 10 });
}

<h1>@ViewData["Title"]</h1>
@if (api.Error != null)
{
    <p>@api.Error.Message</p>
}
@foreach (var booking in api.Response?.Results ?? [])
{
    <p>@booking.Name, @booking.RoomType</p>
}
```

- The gateway calls the API in-process as the current user, and runs its validation. Prefer it to using `Db` in a page
- **The gateway doesn't check the API's auth attributes**, like `[ValidateHasRole]`. Add `[Authorize]` with the same roles to the page or its `PageModel`, otherwise anyone who can open it can use the API
- `ApiAsync()` doesn't throw. Check `api.Succeeded` or `api.Error`
- Query APIs return `Response.Results`. `Response.Total` is 0 unless you set `Include = "total"`

## Submit a form

Bind the Request DTO in a `PageModel`, e.g. `Pages/NewBooking.cshtml.cs`:

```csharp
using Microsoft.AspNetCore.Authorization;
using Microsoft.AspNetCore.Mvc;
using Microsoft.AspNetCore.Mvc.RazorPages;
using MyApp.ServiceModel;
using ServiceStack;

namespace MyApp.Pages;

[Authorize(Roles = "Employee")]
public class NewBookingModel : PageModel
{
    public ResponseStatus? Error { get; set; }

    public async Task<IActionResult> OnPostAsync(string name, RoomType roomType)
    {
        var gateway = HostContext.AppHost.GetServiceGateway(Request.ToRequest());
        var api = await gateway.ApiAsync(new CreateBooking {
            Name = name, RoomType = roomType, RoomNumber = 1, Cost = 100, BookingStartDate = DateTime.UtcNow,
        });
        if (api.Succeeded)
            return Redirect("/latest-bookings");

        Error = api.Error;
        return Page();
    }
}
```

```html
@page "/new-booking"
@model MyApp.Pages.NewBookingModel

<form method="post">
    @if (Model.Error != null)
    {
        <p>@Model.Error.Message</p>
    }
    <input name="name" />
    <select name="roomType" asp-items="Html.GetEnumSelectList<RoomType>()"></select>
    <button type="submit">Save</button>
</form>
```

Validation is on the Request DTO. Don't repeat it in the page.

## Authentication

Protect a page with `@attribute [Authorize]`, or `[Authorize(Roles = "Employee")]` on its `PageModel`. The API also needs its own `[ValidateHasRole]` attribute, which protects it from HTTP requests. Each only protects its own way in, so add both.
