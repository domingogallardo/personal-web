---
title: "The return of the personal computer"
date: 2026-12-05
draft: false
tags:
  - "LLMs"
  - "newsletter"
  - "education"
params:
  illustrated_article: true
---

> AI brings us closer to the original vision of the personal computer as a tool we can adapt to our needs. Today we can build applications and put our data to work without knowing how to program.

{{< figure src="/posts/la-vuelta-del-ordenador-personal/ilustracion-crear-app-de-gastos-con-codex.png" alt="Codex creating an expense tracker" width="602" >}}

AI agents like Codex and Claude Code can build entire applications, letting us turn our ideas into working programs without writing code. Programming is still here and still valuable, but it no longer has to be a barrier to getting started. Millions of people will be able to make their computers into truly personal tools.

The best way to see what this opens up is to try it ourselves. We’ll build a small app for an everyday need: keeping track of our expenses. We’ll use Codex to build it and Tailscale to access it from our phone, then see what we can do with the data it saves on our computer.

The expense tracker is just one example. You can apply the same idea to your own needs, from keeping track of what you read or planning meals for the week to organising a photo collection or following the progress of a personal project. Increasingly, the possibilities depend on your imagination more than on the technology.

I invite you to follow the steps in this article and then think of one small everyday need you’d like to have an app for.

## 1. Reclaiming the personal computer

When Apple started selling the Apple II in 1977, people still needed an explanation of what a personal computer was for[^1]. Apple’s ads suggested writing video games, teaching children maths or keeping track of household expenses and recipes.

{{< figure src="/posts/la-vuelta-del-ordenador-personal/anuncio-apple-ii-revista-byte-1977.png" alt="1977 Apple II advertisement in BYTE" caption="An advertisement for the Apple II in BYTE magazine, 1977. Cited in [*The Useful Personal Computer*](https://technicshistory.com/2025/11/02/the-useful-personal-computer/)." >}}

Steve Jobs called the computer a “bicycle for the mind”. Just as a bicycle lets us travel farther on our own muscle power, a computer can extend what we can do with our minds.

That idea struck a chord the first time I heard it. In the 1980s, barely into my twenties, I taught BASIC to eighth-graders to pay for my first Spectrum. That was when I began to think programming could be that bicycle: a way to learn to “put your thoughts in order” and build your own tools. Later I discovered Smalltalk, Alan Kay and Seymour Papert’s _Mindstorms_. Programming was central to all of them.

Over the years we’ve come back to these ideas through Logo, computational thinking and STEM education. Yet for most people, programming has never become an everyday activity.

With AI we can now recover part of that early dream and shape our computers around our needs, even if we can’t program. Learning to program still has enormous educational value, but we can start making our own tools without it. [Maggie Appleton](https://maggieappleton.com/home-cooked-software) writes about a new era of _home-cooked software_: little applications made to meet personal needs. And [Avery Pennarun](https://tailscale.com/blog/100x-more-programmers), a co-founder of Tailscale, suggests that AI could increase the number of people able to create programs a hundredfold.

Let’s put the idea into practice.

## 2. Building our app with Codex

We’ll build a very simple application for recording personal expenses. Keeping it small will let us look at how the pieces fit together without getting lost in the details.

We could use another assistant, such as Claude Code or Cursor. I chose Codex because it’s the one I use regularly. The screenshots are from a Mac. Some steps will differ on Windows or Linux, but the idea is the same.

### Setting up the project

First, install the ChatGPT desktop app and sign in. We can start on the free plan, though its limits are tighter than on a paid plan. Codex usage limits [depend on the plan](https://help.openai.com/en/articles/11369540-using-codex-with-your-chatgpt-plan).

In the ChatGPT app, choose Codex from the dropdown. On the Mac desktop, create a folder called `Mis apps` (“My apps”), with another folder inside it called `Mis gastos` (“My expenses”).

In Codex, create a project called `Mis gastos` and select that folder as its workspace. That’s where we’ll find the code, the data and the instructions for running the app.

{{< figure src="/posts/la-vuelta-del-ordenador-personal/codex-proyecto-mis-gastos.png" alt="The Mis gastos project in Codex" width="650" caption="The Mis gastos project in Codex, ready for its first instruction." >}}

Working with Codex feels much like using ChatGPT: we give the model instructions in a chat and talk things through with it[^2]. The selector at the bottom of the chat lets us choose the model. GPT-6.2 Sol Medium is more than enough for a small app like this.

Codex will be creating files and running commands on our computer, so we also choose its permissions. The screenshot shows automatic approval: Codex asks us about actions that need further approval. Full access grants broad permission to access files, connect to the internet and run commands. At the more restrictive end, we can tell it to ask for approval more often.

{{< figure src="/posts/la-vuelta-del-ordenador-personal/codex-modos-de-aprobacion.png" alt="Approval settings in Codex" width="388" caption="The Codex permissions menu with “Approve automatically” selected." >}}

We want to record expenses and keep them in a text file we can work with later. Here’s what we ask Codex.

```text
Build a simple web app I can use to record my personal expenses. Save the data in a text file so I can work with it and analyse it later.
```

We leave the programming language, file format and design of the interface up to Codex. Once we see the result, we can change the interface or reorganise the files.

During testing, Codex may take control of the computer to check how the app looks. We can watch in a small window at the top of the chat.

After spending some time thinking, writing the code and testing it, Codex explains what it built.

{{< figure src="/posts/la-vuelta-del-ordenador-personal/codex-creacion-de-mis-gastos.png" alt="Codex builds the expense tracker" caption="Codex explains what it built and how to open Mis gastos on the Mac." >}}

Codex saves the program in our project folder and tells us how to open it. In this first version, the launcher opens a Terminal window and starts the server there. When we open the app in a browser, we can see the incoming requests in that window.

{{< figure src="/posts/la-vuelta-del-ordenador-personal/mis-gastos-servidor-en-terminal.png" alt="The app server running in Terminal" width="537" caption="The Terminal window shows the local address where we can open Mis gastos." >}}

We open the address Codex gives us in the browser, and there’s our first version.

{{< figure src="/posts/la-vuelta-del-ordenador-personal/mis-gastos-primera-version-en-safari.png" alt="The first version in Safari" caption="The first version of Mis gastos open in Safari." >}}

In this version, pressing `Ctrl+C` in the Terminal window stops the server. If we reload the page now, the browser tells us it can’t connect.

To open the app again, we just double-click the launcher in Finder. We can also inspect the files there even when Codex is closed.

### Improving the app

The first version gives us something to try. After using it for a while, we can tell what’s missing and what’s in the way. We want the page to open directly on the monthly summary, so we ask Codex to remove the “Mis gastos” header and the button for downloading the CSV. If we want to open `gastos.csv`, it’s already in the project folder.

{{< figure src="/posts/la-vuelta-del-ordenador-personal/codex-retira-cabecera-y-descarga-csv.png" alt="Removing the header and CSV download button" width="742" caption="We ask Codex to remove the header and the CSV download button." >}}

We also ask it to put the month’s name prominently above the total. That way, when we change the period, we can see at a glance which month the figure belongs to. After each change, we can reload the page to see how it looks. If Codex says the app needs restarting, we stop it in Terminal and open it again.

{{< figure src="/posts/la-vuelta-del-ordenador-personal/codex-destaca-el-mes-del-resumen.png" alt="Highlighting the month in the summary" caption="We ask Codex to highlight the month the total belongs to." >}}

To check that everything works, we enter a description, category, date and amount for a couple of expenses. When we save them, they appear in the history and count towards the monthly total.

{{< figure src="/posts/la-vuelta-del-ordenador-personal/mis-gastos-resumen-mensual-e-historial.png" alt="Monthly total and expense history" width="580" caption="The summary shows the total for the month, and the history lists each expense separately." >}}

We can now record expenses from our computer’s browser. Let’s open the same app on our phone.

## 3. Using the app on a phone

So far we’ve used an address beginning with `127.0.0.1` in the Mac’s browser. That number means “this device”. If we enter it on the iPhone, Safari looks for the app on the phone itself. We want it to reach the Mac, even when we’re away from home.

For that we’ll use Tailscale. Install it [on the Mac](https://tailscale.com/docs/install/mac) and [on the iPhone](https://tailscale.com/docs/install/ios), then sign in to the same account on both. On the iPhone, accept the VPN configuration when prompted and check that Tailscale is connected. The two devices now share a private network that also works when the phone is using mobile data.

To open the app in Safari, we’ll use Serve, a feature included with Tailscale. Serve receives the iPhone’s request over our private network and forwards it to the app running on the Mac.

We open another Codex chat[^3] in the `Mis gastos` project and ask it to set up access.

```text
I want to use Mis gastos on my iPhone through Tailscale Serve and keep using it locally on my Mac. Configure Serve to run in the background. Have Tailscale and Mis gastos start when I log in, and have macOS relaunch the app if the server exits. Adapt the app if needed. Check local access and give me the private HTTPS address so I can try it in Safari on my iPhone.
```

Codex checks which port the app uses and configures [Tailscale Serve](https://tailscale.com/docs/reference/tailscale-cli/serve). If anything else needs doing, it tells us how. When it finishes, it gives us the HTTPS address for our Mac.

To try the app as if we were away from home, we turn off Wi-Fi on the iPhone, leave mobile data and Tailscale connected, and open the link in Safari. Let’s record a test purchase: a book for €15.40 in the `Compras` (shopping) category.

{{< figure src="/posts/la-vuelta-del-ordenador-personal/mis-gastos-formulario-en-iphone.png" alt="The expense form on an iPhone using mobile data" class="portrait" caption="Before we save the test expense, the form shows “Libro” (book), the “Compras” (shopping) category and the amount, €15.40. The iPhone is connected over 5G." >}}

Back on the Mac, we reload the page or open `gastos.csv` to check that the book is there. We entered it on the phone, and it’s been saved on the Mac.

{{< figure src="/posts/la-vuelta-del-ordenador-personal/mis-gastos-libro-en-el-csv.png" alt="The book purchase in the CSV file" width="615" caption="The €15.40 book appears in `gastos.csv` on the Mac." >}}

To use Mis gastos from our phone, the Mac must be on and awake, with our user logged in and Tailscale connected. We can close Terminal. Serve runs in the background, and a [macOS launch agent](https://developer.apple.com/library/archive/documentation/MacOSX/Conceptual/BPSystemStartup/Chapters/CreatingLaunchdJobs.html) (`LaunchAgent`) starts the app when we log in and relaunches it if it exits.

## 4. The data is on our computer

So far we’ve used the app through a browser. We can also look directly at the files Codex created, either in Codex itself or in Finder.

Back in the `Mis gastos` folder, there’s `gastos.csv`, with one row per expense, and `categorias.txt`, with one category per line. The first file contains our purchases, including the book we just entered on the phone. The app reads the second file to populate the category dropdown.

{{< figure src="/posts/la-vuelta-del-ordenador-personal/mis-gastos-archivos-en-finder.png" alt="Project files in Finder" width="501" caption="Finder shows the files where Mis gastos stores expenses and categories." >}}

Clicking a file link in Codex opens a panel on the right where we can inspect and edit it. In Finder, we can right-click the file and open it in TextEdit or, for a CSV, in Numbers or Excel.

{{< figure src="/posts/la-vuelta-del-ordenador-personal/gastos-csv-abierto-en-codex.png" alt="The CSV file open in Codex" width="498" caption="Codex shows the contents of `gastos.csv`, with one row per expense." >}}

Here’s a simple experiment. Open `gastos.csv` in TextEdit, record another expense in the app, then reopen the file. At the bottom there’s a new row containing the details we just entered.

Now let’s add a category. Open `categorias.txt` as a plain text file in TextEdit, add “Mascotas” (pets) on a new line and save it. Reload the page, and “Mascotas” is available when we enter an expense. If we rename an existing category, earlier expenses keep the name they had when we saved them. We can update those by editing them in the history.

{{< figure src="/posts/la-vuelta-del-ordenador-personal/mis-gastos-categoria-mascotas.png" alt="The new pets category in the file and dropdown" width="334" caption="Adding “Mascotas” (pets) to `categorias.txt` makes the category available in the form." >}}

Keeping our data in a text file has other advantages. To make a backup of our expenses, we just copy `gastos.csv`. And if we want to find out how much we’ve spent in each category, we can open a copy of the file in a spreadsheet.

## 5. Analysing our expenses

### Making a chart in Numbers

Let’s try Numbers. In Finder, make a copy of `gastos.csv` and drag it onto the Numbers icon. The date, description, category and amount should appear in separate columns, alongside the `id` column the app uses to identify each expense. If each row appears in a single column, select the table, open the import settings in the Format sidebar and choose the semicolon as the delimiter. Before moving on, check that a value like `1,50` has been read as a number. [Importing a text file into Numbers](https://support.apple.com/en-us/guide/numbers/tan9f3c54bdc/mac).

Now we can make a chart that answers a specific question: where did most of our money go? Select the table and create a pivot table with `categoria` as the rows and the sum of `importe_eur` as the values. Select the categories and their subtotals, leave out the grand total, and create a bar chart. If we only entered two or three test expenses, we can add a few more to the app and import a fresh copy. [Creating a pivot table in Numbers](https://support.apple.com/en-us/guide/numbers/tan7f62056cf/mac) · [Creating a bar chart](https://support.apple.com/en-us/guide/numbers/tan727160fa/mac).

{{< figure src="/posts/la-vuelta-del-ordenador-personal/mis-gastos-grafico-por-categoria.png" alt="Expenses by category" width="334" caption="The Numbers chart lets us compare how much we spent in each category." >}}

### Asking Codex for a report

We can also go back to Codex to ask questions about the same file. For example, once we’ve been recording expenses for several months, we could open another chat in the project and ask for a report.

```text
Read gastos.csv and compare the last two complete months.
Tell me which categories changed the most in terms of spending, and make a chart.
Save the report separately and leave both gastos.csv and the app as they are.
```

To check the figures in the report, we can filter by the same dates in Numbers and compare the totals.

On the phone we still have a simple form for recording expenses. For analysis we use the file the form has been filling, without needing to add new features to the app.

## 6. Returning to the personal computer

We started by asking for an app to record expenses. Now we can enter a book purchase on a phone, find it in a file on our computer and use it to chart what we spent that month. Once the app is built, we can close Codex and carry on using it. We’ll open Codex again when we want to change something or ask a new question of the data.

Perhaps that’s one way to recover the idea of the bicycle for the mind. One reason that vision may never have fully materialised is that our computers have been constrained by other people’s software. We’ve used apps that came only close to what we needed, without the freedom we’d have liked to modify them, combine their features or integrate their data. For too long, we’ve had to adapt the way we work to decisions made by the people who design the software we install.

AI lets us start to turn that relationship around. We can imagine a tool, build it, use it and keep developing it as our needs change. We can also keep the data we generate, explore it from new perspectives and use it in applications we haven’t yet imagined.

What’s interesting goes beyond making software easier to build. Building it can become an everyday creative activity, open to anyone. In doing so, we’re recovering the deeper meaning of the word “personal” that we started applying to our computers decades ago.

[^1]: “Personal computer” was just one of the names people used at the time for this curious device you could connect to a television. As Chris McDonald recounts in [The Useful Personal Computer](https://technicshistory.com/2025/11/02/the-useful-personal-computer/), other names included “microcomputer”, “home computer” and even “appliance computer”.

[^2]: When a chat gets long, Codex can summarise the earlier context and carry on. If we move to a different part of the project, we can start a fresh chat and tell it what we want to work on.

[^3]: Chats in the same project share its folder, so Codex can examine the existing files and use that context in another chat. Here, Codex left instructions in `README.md` for starting the app, along with a description of where it stores the data. The file is a guide for us and gives Codex a starting point in a new chat.
