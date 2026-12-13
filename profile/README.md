# Abstractions

**Your business should not have to adapt to rigid IT systems.**

[Abstractions](https://abstractions.no) is a software consultancy in Oslo. We develop flexible solutions that support the business, and that can be adapted
and developed further as its needs change. We value understanding the business as highly as our technical expertise, and we solve concrete, tangible
problems.

Our people have experience from some of the largest companies in Norway, and several of its largest and most demanding organisations have been our
clients. We put high competence ahead of high headcount, and that is why we have chosen to be a smaller, agile and flexible team.

To us, abstraction is not about theory. It is the ability to lift our eyes from the lines of code and see the bigger picture.

Below are some of the tools and libraries that we have decided to share. **Their documentation is on [the documentation site](https://docs.abstractions.no),** with getting
started, guides and references, listed by group and by tag. Each repository below holds the documentation of a product as it is published with each
release, and its changelog.

## Blazor components

Components for Blazor Server and Blazor WebAssembly, with live examples to try.

- [Form protection](https://github.com/Abstractions-AS/form-protection): Protects a Blazor form from spam tools, in every render mode, a static form included - a ticket, honeypot fields, a minimum time to fill it in, and the challenge of a provider, the bundled proof of work or a service as Turnstile, hCaptcha, Friendly Captcha or reCAPTCHA v3.
- [SVG components](https://github.com/Abstractions-AS/svg-components): An SVG of the site's static assets in a Blazor page, inlined or as an object, in every render mode - inlined, it is part of the page, reachable from its styles and scripts.

## Visual Studio extensions

Extensions for Visual Studio, and the packages that do the same on a build server.

- [Abstractions Sass Compiler](https://github.com/Abstractions-AS/sass-compiler): Compile Sass and SCSS to CSS in Visual Studio and on your build server, without Node.js.

## Libraries

Libraries that applications adopt on their own.

- [Documentation System](https://github.com/Abstractions-AS/documentation-system): Write the documentation of your product once, in Markdown in its repository, and have it shown with live examples on a documentation site.

## Integrations

Connections to the services and systems that applications work with.

- [Domeneshop](https://github.com/Abstractions-AS/integrations-domeneshop): Clients for the API of Domeneshop, the Norwegian registrar and DNS host: domains, DNS records and dynamic DNS, with a .NET tool for the command line.
- [Vehicle data](https://github.com/Abstractions-AS/integrations-svv-vehicledata): Look up vehicles registered in Norway in the vehicle register of Statens vegvesen, by license plate or chassis number, from .NET.

## Agent skills

Skills for Claude Code, GitHub Copilot and other agents, which the packages copy into a repository.

- [Abstractions Conventions](https://github.com/Abstractions-AS/conventions): The conventions of the Abstractions repositories, as agent skills: layout, code style, tests, documentation, packages and releases.
- [Abstractions AgentSkills Targets](https://github.com/Abstractions-AS/agent-skills-targets): The build step that copies the agent skills of a project's packages into its repository, for Claude Code, GitHub Copilot and other agents.

## Other packages

Small packages that other products use, and that can be used on their own.

- [Cross-platform LibSass](https://github.com/Abstractions-AS/sass-compiler): LibSassHost with LibSass for Windows and Linux, side by side, as the Abstractions Sass Compiler uses it.
- [Cross-platform ChakraCore](https://github.com/Abstractions-AS/sass-compiler): DartSassHost with the ChakraCore engine for Windows, Linux and macOS, as the Abstractions Sass Compiler uses it.
- [Abstractions Build](https://docs.abstractions.no/build): Build packages for .NET projects, as an npm bundle built once per build and packed with what it wrote, with its npm setup checked as you type.
