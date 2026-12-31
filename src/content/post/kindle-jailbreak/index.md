---
title: "I jailbroke my Kindle and turned it into an motivational desk frame"
description: "My notes about how I jailbroke my Kindle Oasis 2 and installed a 4-paned dashboard with a different mini-app in each pane."
publishDate: "2026-12-31"
tags: ["kindle", "jailbreak", "trmnl", "koreader"]
draft: false
coverImage:
    src: "./kindle-trmnl-dashboard.jpeg"
    alt: "Photo of a Kindle Oasis 2 with a TRMNL dashboard with 4-pane layout."
---

At the start of December, Amazon announced it was [shutting down its India Kindle store](https://techcrunch.com/2026/12/01/amazon-is-shutting-down-its-kindle-e-book-store-in-india/) starting Feb 27, 2027. After that, Indian customers must purchase ebooks from the US store at exorbitant prices using international credit/debit cards.

I was beyond irked. I’ve been a Kindle user for nearly a decade and purchased several titles that would be otherwise inaccessible due regional availability or price. In my mind, I had paid a steep upfront cost of owning a Kindle device in exchange for getting books at affordable rates compared to their paperback editions. Shuttering of the India store not only broke that premise, it rendered my device pretty useless with support for just existing Kindle books and PDFs.

So, I decided to repurpose the device into something functional and inspiring. It’s my device after all and I should get to decide what I do on it. Believe me, it’s capable of so much more than what Amazon makes you think. You could install [KOReader](https://koreader.rocks/) with a wider support for ebook formats, create [TRMNL](https://trmnl.com/)-like dashboards, or even deploy your own custom software to leverage the capabilities of underlying compute, storage, and e-ink display.

What follows are my notes about how I jailbroke my Kindle Oasis 2 and installed a 4-paned dashboard with a different mini-app in each pane.

## Step 1 - Jailbreaking

The first step to unlock installing custom software is to jailbreak the device. Jailbreaking is the process of exploiting security vulnerabilities in an operating system to gain elevated privileges with the intent to modify or bypass intended restrictions.

Jailbreaking varies depending on the device and its operating system. It used to be a complex process requiring specialized knowledge and tools, but is now quite straightforward through the use of open-source exploits and community-shared guides.

For Kindles, the definitive resource is [kindlemodding.org](https://kindlemodding.org). Click on its getting started button and read all the notices there so you understand the benefits and risks. Keep in mind that jailbreaking will void any warranty and potentially brick the device if done incorrectly. However, bricking is exceedingly rare these days and most up-to-date exploits are safe.

You’ll be redirected to [this wizard](https://kindlemodding.org/jailbreak-wizard.html) where you’ll answer a few questions about your device and the guide will determine the best exploit for your device. For my Oasis, I was recommended SpiderCat which worked flawlessly. Once SpiderCat finished running its scripts and rebooted, my Kindle was jailbroken.

## Step 2 - Install KOReader

You’ve probably heard this before. Worth repeating one more time. Install KOReader onto your device first. Not only is it a more open reader app, its plugin ecosystem is vast and allows for incredible number of things you can do with your device.

Installing is usually straightforward. Most jailbreak exploits will install something called `kpm` (kindle package manager, believe it or not!) to easily install homebrew style packages on your device. Install KOReader by running these commands in Kindle UI’s search bar:

```bash
;kpm update
;kpm upgrade
;kpm install koreader
```

That will add a new book to your library called “KOReader”. Open the book to launch the app. Out of the box, it’s a barebones interface and can leave you confused. I set it to open file explorer by default everytime it was launched. There on top center tap KOReader to access the main menu and you can start exploring its features, including settings and plugins.

## Step 3 - Install Kuroshiro

[Kuroshiro](https://github.com/usetrmnl/kuroshiro) is a self-hosted server for TRMNL. [TRMNL](https://trmnl.com/) produces gorgeous e-ink displays for walls and desks. The magic is in their software, which thankfully they happily share with the community as open source software. That means you can repurpose Kindle and other e-readers as TRMNL devices.

Install Kuroshiro as described in its Github repository. By the end you should have a Docker container running a TRMNL BYOS. You could instead install [Terminus](https://github.com/usetrmnl/terminus) if you prefer a Ruby based solution over a Next.js one. Opening the application in browser will show “connect a device” page by default. Instructions are provided on the page for connecting your TRMNL devices to the Kuroshiro server. However, we’re concerned with Kindle devices so ignore the instructions for now.

## Step 4 - Install trmnl-koreader plugin

It’s the thing that bridges the gap between your e-reader and the TRMNL ecosystem. Just follow the install instructions at [usetrmnl/trmnl-koreader](https://github.com/usetrmnl/trmnl-koreader). The first step asks you to register your device at trmnl.com. No need to do that. We’ll instead register your device with the Kuroshiro server.

Head back to Kuroshiro’s connect page and select the “register by hand” option. Once your device is registered, go to its settings page and expand the identity section to reveal its api key. Use this key in the subsequent steps in the plugin’s installation instructions.

## Step 5 - Create screens and start dashboard

The last step involves configuring the screen layout to display the necessary information on your Kindle. First, install a few plugins of your choice in Kuroshiro. Then go to your device page and add a screen. I have a mashup with four quarters layout with these plugins - xkcd comic, haiku weather, calendar (my own plugin), and zen quotes.

Once you are happy with the screen, test it on Kindle by going to KOReader → Tools → TRMNL Display → Fech screen now. Or launch it by tapping the “start dashboard” option.

Enjoy your new desk frame! On a full charge, it should last several days.