<a href="https://github.com/burakhanulusoy/burakhanulusoy/blob/main/README.tr.md" title="Profili Türkçe görüntüle"><img align="right" height="25" alt="Türkçe" src="https://custom-icon-badges.demolab.com/badge/T%C3%BCrk%C3%A7e-1D5965?style=flat&logo=globe&logoColor=white" /></a>

# Burak Han Ulusoy

**Backend Engineering &nbsp; · &nbsp; Real-Time Systems &nbsp; · &nbsp; Applied AI**<br>
Final-year Computer Engineering student &nbsp; · &nbsp; Ankara, Türkiye

[![LinkedIn](https://custom-icon-badges.demolab.com/badge/LinkedIn-203F60?style=for-the-badge&logo=linkedin-white&logoColor=white)](https://www.linkedin.com/in/burak-han-ulusoy-21378126b)
[![Email](https://img.shields.io/badge/Email-394D65?style=for-the-badge&logo=gmail&logoColor=white)](mailto:burakhanulusoy18@gmail.com)

[Highlights](#engineering-highlights) &nbsp; · &nbsp; [Skills](#technical-skills) &nbsp; · &nbsp; [Activity](#github-activity) &nbsp; · &nbsp; [Contact](#contact)

## About Me

I build **backend services and real-time web applications**. My work spans API design, relational data modeling and browser-based communication. I use C# and SQL for most of my backend work, and Angular and Blazor for client applications.

I’m particularly interested in **keeping systems consistent when events arrive late or go missing**. In a video meeting service, I added a Hangfire job that compares stored meeting and participant records with active LiveKit rooms every ten minutes. It corrects stale connection states and leaves recent changes alone for 30 seconds to avoid overwriting a join or leave event still in flight.

I also work on **authorization and observability**. In a publishing platform, I made role changes take effect on the next authenticated request by checking each token against the account’s current security stamp. A shared MediatR pipeline records request durations and flags slow or failed operations for investigation.

## Engineering Highlights

<table>
  <tr>
    <td width="50%" valign="top">
      <strong>API Architecture</strong>
      <p>I used N-tier architecture to separate HTTP endpoints, business rules and persistence. In a separate API, I used CQRS and MediatR to route commands and queries to separate handlers.</p>
    </td>
    <td width="50%" valign="top">
      <strong>Data &amp; Analytics</strong>
      <p>I used SQL Server and Dapper to analyze <strong>1.5 million simulated e-commerce records</strong>. SQL queries calculated monthly revenue, category totals and customer rankings for a dashboard.</p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <strong>Real-Time Communication</strong>
      <p>I used SignalR for chat, read receipts and call signaling. WebRTC carried audio and video between browsers. I restricted online status updates to each user’s friends.</p>
    </td>
    <td width="50%" valign="top">
      <strong>Payments</strong>
      <p>I integrated iyzico’s 3D Secure checkout and kept orders pending until payment completion succeeded. I logged the order reference at each stage to help diagnose failures.</p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <strong>Applied AI</strong>
      <p>I split articles into sentences and scored them with a multilingual model from Hugging Face. The review screen shows the highest risk score and an excerpt from the sentence that triggered it.</p>
    </td>
    <td width="50%" valign="top">
      <strong>Web Applications</strong>
      <p>I built an Angular interface for catalog management. The API returns products with their categories in a single request, and the interface uses signals to track the product list.</p>
    </td>
  </tr>
</table>

## Technical Skills

<table>
  <tr>
    <td width="34%">
      <strong>Languages</strong><br>
      <sub>Programming and database queries</sub>
    </td>
    <td width="66%">
      <img height="22" alt="C#" src="https://custom-icon-badges.demolab.com/badge/C%23-203F60?style=flat-square&logo=cs&logoColor=white" />
      <img height="22" alt="SQL" src="https://custom-icon-badges.demolab.com/badge/SQL-1D5965?style=flat-square&logo=database&logoColor=white" />
      <img height="22" alt="Python" src="https://img.shields.io/badge/Python-203F60?style=flat-square&logo=python&logoColor=white" />
      <img height="22" alt="Java" src="https://custom-icon-badges.demolab.com/badge/Java-203F60?style=flat-square&logo=java&logoColor=white" />
      <img height="22" alt="TypeScript" src="https://img.shields.io/badge/TypeScript-203F60?style=flat-square&logo=typescript&logoColor=white" />
      <img height="22" alt="JavaScript" src="https://img.shields.io/badge/JavaScript-203F60?style=flat-square&logo=javascript&logoColor=white" />
    </td>
  </tr>
  <tr>
    <td width="34%">
      <strong>Backend &amp; APIs</strong><br>
      <sub>Service design and API contracts</sub>
    </td>
    <td width="66%">
      <img height="22" alt="ASP.NET Core" src="https://img.shields.io/badge/ASP.NET_Core-203F60?style=flat-square&logo=dotnet&logoColor=white" />
      <img height="22" alt="REST API" src="https://custom-icon-badges.demolab.com/badge/REST_API-203F60?style=flat-square&logo=code&logoColor=white" />
      <img height="22" alt="MVC" src="https://custom-icon-badges.demolab.com/badge/MVC-203F60?style=flat-square&logo=workflow&logoColor=white" />
      <img height="22" alt="Swagger" src="https://img.shields.io/badge/Swagger-203F60?style=flat-square&logo=swagger&logoColor=white" />
    </td>
  </tr>
  <tr>
    <td width="34%">
      <strong>Architecture</strong><br>
      <sub>Layers, commands and queries</sub>
    </td>
    <td width="66%">
      <img height="22" alt="N-Tier Architecture" src="https://custom-icon-badges.demolab.com/badge/N--Tier_Architecture-394D65?style=flat-square&logo=stack&logoColor=white" />
      <img height="22" alt="Clean Architecture" src="https://custom-icon-badges.demolab.com/badge/Clean_Architecture-394D65?style=flat-square&logo=stack&logoColor=white" />
      <img height="22" alt="CQRS" src="https://custom-icon-badges.demolab.com/badge/CQRS-394D65?style=flat-square&logo=arrow-switch&logoColor=white" />
      <img height="22" alt="MediatR" src="https://custom-icon-badges.demolab.com/badge/MediatR-394D65?style=flat-square&logo=mediatr&logoColor=white" />
    </td>
  </tr>
  <tr>
    <td width="34%">
      <strong>Identity &amp; Access</strong><br>
      <sub>Authentication and permissions</sub>
    </td>
    <td width="66%">
      <img height="22" alt="Identity" src="https://custom-icon-badges.demolab.com/badge/Identity-394D65?style=flat-square&logo=person&logoColor=white" />
      <img height="22" alt="JWT" src="https://img.shields.io/badge/JWT-394D65?style=flat-square&logo=jsonwebtokens&logoColor=white" />
      <img height="22" alt="OAuth 2.0" src="https://custom-icon-badges.demolab.com/badge/OAuth_2.0-394D65?style=flat-square&logo=key&logoColor=white" />
      <img height="22" alt="Rate Limiting" src="https://custom-icon-badges.demolab.com/badge/Rate_Limiting-394D65?style=flat-square&logo=meter&logoColor=white" />
      <img height="22" alt="Turnstile" src="https://img.shields.io/badge/Turnstile-394D65?style=flat-square&logo=cloudflare&logoColor=white" />
    </td>
  </tr>
  <tr>
    <td width="34%">
      <strong>Application Layer</strong><br>
      <sub>Validation and data mapping</sub>
    </td>
    <td width="66%">
      <img height="22" alt="FluentValidation" src="https://custom-icon-badges.demolab.com/badge/FluentValidation-203F60?style=flat-square&logo=check-circle&logoColor=white" />
      <img height="22" alt="Mapster" src="https://custom-icon-badges.demolab.com/badge/Mapster-203F60?style=flat-square&logo=arrow-switch&logoColor=white" />
      <img height="22" alt="AutoMapper" src="https://custom-icon-badges.demolab.com/badge/AutoMapper-203F60?style=flat-square&logo=workflow&logoColor=white" />
      <img height="22" alt="HttpClient" src="https://custom-icon-badges.demolab.com/badge/HttpClient-203F60?style=flat-square&logo=globe&logoColor=white" />
    </td>
  </tr>
  <tr>
    <td width="34%">
      <strong>Databases</strong><br>
      <sub>Relational and document storage</sub>
    </td>
    <td width="66%">
      <img height="22" alt="SQL Server" src="https://custom-icon-badges.demolab.com/badge/SQL_Server-1D5965?style=flat-square&logo=microsoft-sql-server&logoColor=white" />
      <img height="22" alt="PostgreSQL" src="https://img.shields.io/badge/PostgreSQL-1D5965?style=flat-square&logo=postgresql&logoColor=white" />
      <img height="22" alt="MongoDB" src="https://img.shields.io/badge/MongoDB-1D5965?style=flat-square&logo=mongodb&logoColor=white" />
    </td>
  </tr>
  <tr>
    <td width="34%">
      <strong>Data Access</strong><br>
      <sub>Queries and transactions</sub>
    </td>
    <td width="66%">
      <img height="22" alt="Entity Framework Core" src="https://custom-icon-badges.demolab.com/badge/EF_Core-1D5965?style=flat-square&logo=database&logoColor=white" />
      <img height="22" alt="Dapper" src="https://custom-icon-badges.demolab.com/badge/Dapper-1D5965?style=flat-square&logo=server&logoColor=white" />
      <img height="22" alt="LINQ" src="https://custom-icon-badges.demolab.com/badge/LINQ-1D5965?style=flat-square&logo=filter&logoColor=white" />
      <img height="22" alt="Repository" src="https://custom-icon-badges.demolab.com/badge/Repository-394D65?style=flat-square&logo=repo&logoColor=white" />
      <img height="22" alt="Unit of Work" src="https://custom-icon-badges.demolab.com/badge/Unit_of_Work-394D65?style=flat-square&logo=package&logoColor=white" />
    </td>
  </tr>
  <tr>
    <td width="34%">
      <strong>Real-Time Systems</strong><br>
      <sub>Messaging and browser calls</sub>
    </td>
    <td width="66%">
      <img height="22" alt="SignalR" src="https://custom-icon-badges.demolab.com/badge/SignalR-203F60?style=flat-square&logo=broadcast&logoColor=white" />
      <img height="22" alt="WebRTC" src="https://img.shields.io/badge/WebRTC-203F60?style=flat-square&logo=webrtc&logoColor=white" />
      <img height="22" alt="LiveKit" src="https://custom-icon-badges.demolab.com/badge/LiveKit-203F60?style=flat-square&logo=video&logoColor=white" />
      <img height="22" alt="Blazor" src="https://img.shields.io/badge/Blazor-203F60?style=flat-square&logo=blazor&logoColor=white" />
      <img height="22" alt="WebAssembly" src="https://img.shields.io/badge/WebAssembly-203F60?style=flat-square&logo=webassembly&logoColor=white" />
    </td>
  </tr>
  <tr>
    <td width="34%">
      <strong>AI Integration</strong><br>
      <sub>Voice and content moderation</sub>
    </td>
    <td width="66%">
      <img height="22" alt="OpenAI" src="https://custom-icon-badges.demolab.com/badge/OpenAI-203F60?style=flat-square&logo=openai&logoColor=white" />
      <img height="22" alt="Gemini" src="https://img.shields.io/badge/Gemini-203F60?style=flat-square&logo=googlegemini&logoColor=white" />
      <img height="22" alt="Claude" src="https://img.shields.io/badge/Claude-203F60?style=flat-square&logo=claude&logoColor=white" />
      <img height="22" alt="Hugging Face" src="https://img.shields.io/badge/Hugging_Face-203F60?style=flat-square&logo=huggingface&logoColor=white" />
    </td>
  </tr>
  <tr>
    <td width="34%">
      <strong>Web Interfaces</strong><br>
      <sub>Client applications and dashboards</sub>
    </td>
    <td width="66%">
      <img height="22" alt="Angular" src="https://img.shields.io/badge/Angular-203F60?style=flat-square&logo=angular&logoColor=white" />
      <img height="22" alt="HTML" src="https://img.shields.io/badge/HTML-203F60?style=flat-square&logo=html5&logoColor=white" />
      <img height="22" alt="CSS" src="https://img.shields.io/badge/CSS-203F60?style=flat-square&logo=css&logoColor=white" />
      <img height="22" alt="Bootstrap" src="https://img.shields.io/badge/Bootstrap-203F60?style=flat-square&logo=bootstrap&logoColor=white" />
    </td>
  </tr>
  <tr>
    <td width="34%">
      <strong>Observability</strong><br>
      <sub>Structured logs and diagnostics</sub>
    </td>
    <td width="66%">
      <img height="22" alt="Serilog" src="https://custom-icon-badges.demolab.com/badge/Serilog-1D5965?style=flat-square&logo=log&logoColor=white" />
      <img height="22" alt="Seq" src="https://custom-icon-badges.demolab.com/badge/Seq-1D5965?style=flat-square&logo=pulse&logoColor=white" />
      <img height="22" alt="Elasticsearch" src="https://img.shields.io/badge/Elasticsearch-1D5965?style=flat-square&logo=elasticsearch&logoColor=white" />
      <img height="22" alt="Kibana" src="https://img.shields.io/badge/Kibana-1D5965?style=flat-square&logo=kibana&logoColor=white" />
    </td>
  </tr>
  <tr>
    <td width="34%">
      <strong>Infrastructure</strong><br>
      <sub>Storage and background jobs</sub>
    </td>
    <td width="66%">
      <img height="22" alt="Azure Blob Storage" src="https://custom-icon-badges.demolab.com/badge/Azure_Blob_Storage-394D65?style=flat-square&logo=cloud&logoColor=white" />
      <img height="22" alt="Amazon S3" src="https://custom-icon-badges.demolab.com/badge/Amazon_S3-394D65?style=flat-square&logo=database&logoColor=white" />
      <img height="22" alt="Hangfire" src="https://custom-icon-badges.demolab.com/badge/Hangfire-394D65?style=flat-square&logo=clock&logoColor=white" />
      <img height="22" alt="Docker" src="https://img.shields.io/badge/Docker-394D65?style=flat-square&logo=docker&logoColor=white" />
    </td>
  </tr>
  <tr>
    <td width="34%">
      <strong>Developer Tools</strong><br>
      <sub>Version control, CI and API testing</sub>
    </td>
    <td width="66%">
      <img height="22" alt="Git" src="https://img.shields.io/badge/Git-394D65?style=flat-square&logo=git&logoColor=white" />
      <img height="22" alt="GitHub Actions" src="https://img.shields.io/badge/GitHub_Actions-394D65?style=flat-square&logo=githubactions&logoColor=white" />
      <img height="22" alt="Postman" src="https://img.shields.io/badge/Postman-394D65?style=flat-square&logo=postman&logoColor=white" />
      <img height="22" alt="Visual Studio" src="https://custom-icon-badges.demolab.com/badge/Visual_Studio-394D65?style=flat-square&logo=visualstudio&logoColor=white" />
      <img height="22" alt="VS Code" src="https://custom-icon-badges.demolab.com/badge/VS_Code-394D65?style=flat-square&logo=vscode&logoColor=white" />
    </td>
  </tr>
</table>

## GitHub Activity

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=burakhanulusoy&theme=github_dark" />
  <img width="100%" src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=burakhanulusoy&theme=github" alt="GitHub contribution history" />
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github-profile-summary-cards.vercel.app/api/cards/stats?username=burakhanulusoy&theme=github_dark" />
  <img width="49%" src="https://github-profile-summary-cards.vercel.app/api/cards/stats?username=burakhanulusoy&theme=github" alt="GitHub statistics" />
</picture>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=burakhanulusoy&theme=github_dark" />
  <img width="49%" src="https://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=burakhanulusoy&theme=github" alt="Repositories by language" />
</picture>

</div>

### Daily Contributions

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-activity-graph.ashutosh-dwivedi0710.workers.dev/graph?username=burakhanulusoy&bg_color=0D1117&color=BDD0E3&line=58A6FF&point=BDD0E3&area=true&area_color=234B76&hide_border=true&hide_title=true" />
  <img width="100%" src="https://github-readme-activity-graph.ashutosh-dwivedi0710.workers.dev/graph?username=burakhanulusoy&bg_color=FFFFFF&color=294864&line=1D5965&point=203F60&area=true&area_color=9FC4CD&hide_border=true&hide_title=true" alt="Daily GitHub contributions" />
</picture>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/burakhanulusoy/burakhanulusoy/output/github-contribution-grid-snake-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/burakhanulusoy/burakhanulusoy/output/github-contribution-grid-snake.svg" />
  <img width="100%" src="https://raw.githubusercontent.com/burakhanulusoy/burakhanulusoy/output/github-contribution-grid-snake.svg" alt="Snake animation on my GitHub contribution calendar" />
</picture>

## Contact

I’m looking for a software engineering internship with a team building APIs, data platforms or real-time applications. I also welcome opportunities to collaborate on applied AI.

[burakhanulusoy18@gmail.com](mailto:burakhanulusoy18@gmail.com) &nbsp; · &nbsp; [LinkedIn](https://www.linkedin.com/in/burak-han-ulusoy-21378126b) &nbsp; · &nbsp; [Back to top ↑](#burak-han-ulusoy)
