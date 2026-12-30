---
title: "Two talks in one week: AI agents and decision models"
description: "A technical recap of my talks at WordCamp Bengaluru and WeAreDevelopers 2026: how AI agents work, and when not to use an LLM."
publishDate: "2026-12-30"
tags: ["ai", "agents", "llm", "decision-models", "wordpress", "conference"]
draft: false
---

In late November, I gave two talks in Bangalore, just four days apart. My talk at WordCamp Bengaluru was about the building blocks of an AI agent. My talk at WeAreDevelopers India was about why you don't need to send every AI task to an LLM. The audiences and the topics were quite different. However, both talks share a common idea, which is that **the model is only one part of your app, and you should be clear about the job you're giving it**.

I've already written about my experiences at both events on my personal blog ([WordCamp](https://anuragbhandari.com/speaking/wordcamp-bengaluru-2026-my-first-wc-as-a-speaker-2333/) and [WeAreDevelopers](https://anuragbhandari.com/speaking/wearedevelopers-2026-decision-models-for-developers-who-use-llms-2348/)). Those posts are more like diary entries. In this one, I will stick to the technical side of things.

## Talk 1: How an AI agent works in WordPress

There's a lot of noise about AI agents these days, but very little concrete understanding of how they work. So I decided to [take one apart](https://bengaluru.wordcamp.org/2026/session/how-an-ai-agent-works-in-wordpress/) on stage.

An AI agent is made up of three things: a goal, a set of tools, and a loop. There is also a model in the middle of it all, but the model never does anything by itself. It only picks a function and fills in its arguments. The actual work is done by your code.

![Slide: "The model picks, your code acts". The model returns refund_order with id 1042, and your code runs the WooCommerce refunds route.](./model-picks-code-acts.png)

That is good news for WordPress developers, because you already have the tools. They are the REST routes and action hooks that you wrote years ago. The model is a component that you can swap out later.

I used WooCommerce as my example because it has tasks that take many steps to do by hand. For instance, refunding an order takes six screens. You go to Orders, filter by status, find the order, click Refund, fill in the line item, quantity and amount, and then confirm. Anyone who has run an online store knows these steps by heart. With an agent, you can simply press Cmd-K and type "refund order 1042". The agent shows you a preview of what's about to happen, and you confirm it.

So what does the code behind this look like? There are 28 tools, and each one is an existing WooCommerce REST route with a name, a description and a JSON schema. A single piece of code runs any of these tools with the permissions of the signed-in admin. I didn't have to write any refund logic, because WooCommerce already knows how to process refunds. The code is far less impressive than the demo, and that is exactly what I wanted to show. You could point the tools at another plugin's routes, and the same loop would run them.

It's also worth noting that much of an agent's reliability comes from your code and not from the model. The confirmation step is a good example of this.

(Disclosure: the plugin I used in the demo, [Hoobert](https://wordpress.org/plugins/hoobert/), is my own. It's free, and you don't need it to follow this pattern.)

## Talk 2: Decision models for developers who use LLMs

If you look at the AI features in your backlog, you will notice that many of them don't need the model to write anything. They only need it to make a decision. Is this support ticket urgent? Which tool should the agent call next? Does this review break the content policy? In each of these cases, you already know all the possible answers, and there are only a few of them.

Still, the way we usually build such features is by putting the message and the list of labels in a prompt, sending it to a general-purpose LLM, and then reading the label from its reply. I've done it this way too, and it does work. The downside is that you pay for sending the whole list of labels on every call, and you have to wait for the reply to come back over the network. You can use structured outputs to stop the model from making up new labels, but that doesn't reduce the cost or the waiting time.

This is where decision models come in. A **decision model** reads some text and returns one answer from a set of answers that you have defined, usually along with a probability. It cannot give an answer that is not on your list. The trade-off is that it needs labelled examples to learn from, whereas an LLM doesn't need any.

There are a few options available today. You can fine-tune an encoder from the BERT family, such as ModernBERT or DeBERTa. You can use Jev, which is a hosted and closed model, or Laya, which is an open-weights model built on ModernBERT-large. There are also small task-specific models, such as the Fern models that we build at [antelligent](https://antelligent.org/) (you can fine-tune one on [Fernfly](https://fernfly.com/)).

### Three questions to ask

How do you know if a decision model is right for your feature? I ask these three questions:

1. **Does the request repeat?** This means you receive the same kind of request many times a day.
2. **Is the output structured?** The output should be something like a label, a score or a function call, and not free-flowing text.
3. **Is the set of answers finite?** You should be able to list all the possible answers today.

If the answer to all three questions is yes, you should try a decision model first. If the answer to any of them is no, an LLM is probably the better choice.

### The demo

For my demo, the task was to sort a bank's support messages into one of 77 intents, using the [Banking77](https://huggingface.co/datasets/PolyAI/banking77) dataset. Here is how three models performed on 3,080 test messages:

|                            | Claude Haiku 5.5 | ModernBERT-base | Fern Pinna (1.5B)  |
| -------------------------- | ---------------- | --------------- | ------------------ |
| Training examples          | 0                | 10,003          | 10,003             |
| Accuracy                   | 86.0%            | **93.6%**       | 90.5%              |
| Latency (p50)              | 1,109 ms         | **13 ms**       | 261 ms             |
| Cost per 10,000 calls      | $0.8263          | **$0.0461**     | flat $49 a month   |

There are a few caveats to keep in mind before taking these results on face value. The timings for Haiku and Fern include the time spent on the network, while ModernBERT was running on my laptop. The cost for ModernBERT is an estimate, which assumes that you run it on a cloud machine with the same chip and keep that machine busy. Finally, Fern is built by my own company, although it was not the most accurate model in this test.

You also don't have to choose just one model. You can send every message to the decision model first, and then send it to an LLM only if the decision model isn't confident about its answer.

![Slide: "Using both in one product". A decision model answers when its confidence is above 0.9, otherwise the message goes to an LLM or a person.](./confidence-routing.png)

In my test, ModernBERT was confident enough to handle 90.6% of the messages on its own, and the LLM handled the rest. Together, they were **93.9% accurate at a cost of $0.1516 per 10,000 calls**. That is less than a fifth of what it costs to send everything to the LLM.

However, a high confidence score doesn't guarantee a correct answer. For example, when you ask my ModernBERT model "Can I get a cheque book?", it is 98% sure of its answer, but the answer is wrong. That is why you should test these models on your own data. Label a few hundred real requests by hand, and keep some of them aside for testing. Then run each model on those test requests, and compare their accuracy, latency, cost and the number of examples they needed.

If you'd like to know more, the [demo code](https://github.com/antelligent-org/decision-models-demo) is on GitHub and the [slides are here](https://anu-rock.netlify.app/decision-models-for-developers.html). You can also watch the [full session](https://www.wearedevelopers.com/videos/100667-decision-models-for-developers-who-use-llms) if you have the time.

## Putting the two together

The two topics are connected. In an AI agent, choosing which tool to call is also a decision. If your agent receives the same kinds of requests again and again, and has a fixed set of tools, you may not need a large model for this step. You would still need an LLM for something like writing a reply to an angry customer.

In short, pick the model based on the job that it needs to do.

## Further reading

**The experiences, on my personal blog**

- [WordCamp Bengaluru 2026 – my first WC as a speaker](https://anuragbhandari.com/speaking/wordcamp-bengaluru-2026-my-first-wc-as-a-speaker-2333/)
- [WeAreDevelopers 2026 – Decision models for developers who use LLMs](https://anuragbhandari.com/speaking/wearedevelopers-2026-decision-models-for-developers-who-use-llms-2348/)

**Slides and recording**

- [How an AI agent works in WordPress](https://anu-rock.netlify.app/how-an-ai-agent-works-in-wordpress.html) (WordCamp deck)
- [Decision models for developers who use LLMs](https://anu-rock.netlify.app/decision-models-for-developers.html) (WeAreDevelopers deck)
- [Session recording](https://www.wearedevelopers.com/videos/100667-decision-models-for-developers-who-use-llms) from WeAreDevelopers

**Code and tools**

- [Decision models demo](https://github.com/antelligent-org/decision-models-demo) on GitHub
- [Fernfly](https://fernfly.com/), to fine-tune a Fern model on your own tools
- [Hoobert](https://wordpress.org/plugins/hoobert/), the plugin from the WordCamp demo

---

Until next time,  
Cheers ✌️
