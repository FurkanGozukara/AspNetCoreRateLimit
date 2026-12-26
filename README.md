<!-- SECOURSES:START -->
<div align="center">

# AspNetCoreRateLimit: Rate Limiting for ASP.NET Core

**ASP.NET Core middleware that limits how many requests one IP address or client can send to a Web API or MVC app in a second, minute, hour or day.**

<a href="https://www.patreon.com/c/SECourses"><img src="https://img.shields.io/badge/Patreon-Get%20the%20files-F96854?style=for-the-badge&amp;logo=patreon&amp;logoColor=white" alt="SECourses on Patreon"></a>
<a href="https://furkangozukara.com/"><img src="https://img.shields.io/badge/Guide-furkangozukara.com-0EA5E9?style=for-the-badge&amp;logo=readthedocs&amp;logoColor=white" alt="Guide on furkangozukara.com"></a>
<a href="https://www.youtube.com/watch?v=C24nuva9dkU"><img src="https://img.shields.io/badge/YouTube-SECourses-C50C0C?style=for-the-badge&amp;logo=youtube&amp;logoColor=white" alt="SECourses video tutorial on YouTube"></a>
<a href="https://discord.com/servers/software-engineering-courses-secourses-772774097734074388"><img src="https://img.shields.io/badge/Discord-Community-5865F2?style=for-the-badge&amp;logo=discord&amp;logoColor=white" alt="SECourses Discord community"></a>

</div>

> [!IMPORTANT]
> **This repository is made to be only used by SECourses Patreon members.** Get the SECourses 1-click installers, files and updates from Patreon: **[SECourses on Patreon](https://www.patreon.com/c/SECourses)**
>
> Not a member, or want to use this repository in another way? Ask me through [the About page of furkangozukara.com](https://furkangozukara.com/about/).
>
> Original project: [stefanprodan/AspNetCoreRateLimit](https://github.com/stefanprodan/AspNetCoreRateLimit)

AspNetCoreRateLimit by stefanprodan adds two middlewares to an ASP.NET Core app, one that counts requests by IP address and one that counts them by client ID. Each can hold several limits, for single URLs or for the whole API, and the counters can live in memory or in Redis.

This repository is maintained by SECourses for SECourses Patreon members and .NET learners. If you are learning ASP.NET Core, the free lectures below cover requests, caching, sessions and error handling.

## 📺 Video tutorials

<table>
<tr>
<td width="50%" align="center" valign="top"><a href="https://www.youtube.com/watch?v=C24nuva9dkU"><img src="https://img.youtube.com/vi/C24nuva9dkU/maxresdefault.jpg" width="100%" alt="ASP.NET - MVC - Core - Responsive Web Design - Lecture 13: HttpContext, Cookies, Session, Caching"></a><br><a href="https://www.youtube.com/watch?v=C24nuva9dkU"><b>ASP.NET - MVC - Core - Responsive Web Design - Lecture 13: HttpContext, Cookies, Session, Caching</b></a><br><a href="https://furkangozukara.com/videos/asp-net-mvc-core-responsive-web-design-lecture-13-httpcontext-cookies/">Chapters, notes and transcript</a></td>
<td width="50%" align="center" valign="top"><a href="https://www.youtube.com/watch?v=M9fV_Nu3V1c"><img src="https://img.youtube.com/vi/M9fV_Nu3V1c/maxresdefault.jpg" width="100%" alt="ASP.NET - MVC - Lecture 12: Static Content Serving, Exception Handling, Custom 404 Page, Logging DB"></a><br><a href="https://www.youtube.com/watch?v=M9fV_Nu3V1c"><b>ASP.NET - MVC - Lecture 12: Static Content Serving, Exception Handling, Custom 404 Page, Logging DB</b></a><br><a href="https://furkangozukara.com/videos/asp-net-mvc-lecture-12-static-content-serving-exception-handling/">Chapters, notes and transcript</a></td>
</tr>
<tr>
<td width="50%" align="center" valign="top"><a href="https://www.youtube.com/watch?v=77iDUQd4x90"><img src="https://img.youtube.com/vi/77iDUQd4x90/maxresdefault.jpg" width="100%" alt="ASP.NET Core 5 - MVC - Bootstrap - Responsive Web Programming - Lecture 1: First Web Application"></a><br><a href="https://www.youtube.com/watch?v=77iDUQd4x90"><b>ASP.NET Core 5 - MVC - Bootstrap - Responsive Web Programming - Lecture 1: First Web Application</b></a><br><a href="https://furkangozukara.com/videos/asp-net-core-5-mvc-bootstrap-responsive-web-programming-lecture-1/">Chapters, notes and transcript</a></td>
</tr>
</table>

## 📖 Guides on furkangozukara.com

- [ASP.NET Core MVC Full Course - C# And BootStrap Version 5 - Responsive Web Programming With Tutorials 👨‍💻 (FREE)](https://furkangozukara.com/playlists/asp-net-core-mvc-full-course-c-and-bootstrap-version-5-responsive-web/): A free ASP.NET Core MVC course: build a responsive website with C# and Bootstrap 5.
- [C# .NET Core Programming: Tips - Guides - Best Practices - Tutorials](https://furkangozukara.com/playlists/c-net-core-programming-tips-guides-best-practices-tutorials/): Welcome to our C# .NET Core Programming playlist!

## 🧩 Related SECourses apps and posts

- **[C# Async Await Synchronization: Multithreaded Programming in .NET Core](https://www.patreon.com/posts/77858916)**: C# source code that shows how to achieve synchronization in async await multithreaded programming on .NET Core, with an example project using SemaphoreSlim. ([guide](https://furkangozukara.com/apps/c-async-await-synchronization-multithreaded-programming-in-net-core/))

## 🔗 SECourses links

[Patreon](https://www.patreon.com/c/SECourses) · [furkangozukara.com](https://furkangozukara.com/) · [YouTube](https://www.youtube.com/@SECourses) · [Discord](https://discord.com/servers/software-engineering-courses-secourses-772774097734074388) · [Stable Diffusion and generative AI hub](https://github.com/FurkanGozukara/Stable-Diffusion) · [About Dr. Furkan Gözükara](https://furkangozukara.com/about/)

---

## Original project README

<!-- SECOURSES:END -->

AspNetCoreRateLimit
==============

AspNetCoreRateLimit is an ASP.NET Core rate limiting solution designed to control the rate of requests that clients can make to a Web API or MVC app based on IP address or client ID. The [AspNetCoreRateLimit package](https://www.nuget.org/packages/AspNetCoreRateLimit/) contains an IpRateLimitMiddleware and a ClientRateLimitMiddleware, with each middleware you can set multiple limits for different scenarios like allowing an IP or Client to make a maximum number of calls in a time interval like per second, 15 minutes, etc. You can define these limits to address all requests made to an API or you can scope the limits to each API URL or HTTP verb and path.

[![Build status](https://ci.appveyor.com/api/projects/status/jrfxft7anqckn30s?svg=true)](https://ci.appveyor.com/project/stefanprodan/AspNetCoreRateLimit)
[![NuGet](https://img.shields.io/nuget/v/AspNetCoreRateLimit.svg)](https://www.nuget.org/packages/AspNetCoreRateLimit/)
[![NuGet](https://img.shields.io/nuget/v/AspNetCoreRateLimit.Redis.svg)](https://www.nuget.org/packages/AspNetCoreRateLimit.Redis/)
[![GitHub stars](https://img.shields.io/github/stars/stefanprodan/AspNetCoreRateLimit.svg)](https://github.com/stefanprodan/AspNetCoreRateLimit/stargazers)
[![GitHub forks](https://img.shields.io/github/forks/stefanprodan/AspNetCoreRateLimit.svg)](https://github.com/stefanprodan/AspNetCoreRateLimit/network)
[![License: MIT](https://img.shields.io/github/license/stefanprodan/AspNetCoreRateLimit.svg)](https://opensource.org/licenses/MIT)

**Documentation**

[Version 3.x.x Breaking Changes](https://github.com/stefanprodan/AspNetCoreRateLimit/wiki/Version-3.0.0-Breaking-Changes)

Rate limiting based on client IP

- [Setup and configuration](https://github.com/stefanprodan/AspNetCoreRateLimit/wiki/IpRateLimitMiddleware#setup)
- [Defining rate limit rules](https://github.com/stefanprodan/AspNetCoreRateLimit/wiki/IpRateLimitMiddleware#defining-rate-limit-rules)
- [Behavior](https://github.com/stefanprodan/AspNetCoreRateLimit/wiki/IpRateLimitMiddleware#behavior)
- [Update rate limits at runtime](https://github.com/stefanprodan/AspNetCoreRateLimit/wiki/IpRateLimitMiddleware#update-rate-limits-at-runtime)

Rate limiting based on client ID

- [Setup and configuration](https://github.com/stefanprodan/AspNetCoreRateLimit/wiki/ClientRateLimitMiddleware#setup)
- [Defining rate limit rules](https://github.com/stefanprodan/AspNetCoreRateLimit/wiki/ClientRateLimitMiddleware#defining-rate-limit-rules)
- [Behavior](https://github.com/stefanprodan/AspNetCoreRateLimit/wiki/ClientRateLimitMiddleware#behavior)
- [Update rate limits at runtime](https://github.com/stefanprodan/AspNetCoreRateLimit/wiki/ClientRateLimitMiddleware#update-rate-limits-at-runtime)

Advanced configuration

- [Customize the quota exceeded response](https://github.com/stefanprodan/AspNetCoreRateLimit/wiki/Quota-exceeded-response)
- [IP / ClientId resolve contributors](https://github.com/stefanprodan/AspNetCoreRateLimit/wiki/Resolve-Contributors)
- [Use Redis as a distributed counter store](https://github.com/stefanprodan/AspNetCoreRateLimit/wiki/Using-Redis-as-a-distributed-counter-store)
