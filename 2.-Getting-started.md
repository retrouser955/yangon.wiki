# Before you begin

We highly recommend learning the basics of eris, TypeScript and the Discord API before proceeding. Furthermore, we would like to inform you now that Yangon is exclusively for TypeScript as it relies on its types for a good workflow.

# Yangon, a new city for your app

Let us create our first bot using Yangon. The package is split into 3 different sub-packages: core, shwedagon and syringe. We will explore the latter 2 in the other sections but for now, we will just focus on the main package, core.

## Installation

Let's install the packages needed for Yangon.

```bash
$ npm install @yangon-framework/core eris
```

## A basic app

Creating a Yangon app is easy. You start with how any Eris based app starts as and integrate Yangon into it. Following is a basic app that replies a pong to `/ping`

```ts
// index.ts
import { Yangon } from "@yangon-framework/core"
import { Client } from "eris"

// process.env is auto loaded by Yangon!
const client = new Client(`Bot ${process.env.TOKEN}`, {
   intents: ["guilds"]
})

new Yangon(client, {
    commands: path.join(__dirname, "commands")
})

client.connect()
```

And in your `commands/ping.ts` add the following code.

```ts
import { CommandInteraction } from "eris"
import { Command } from "@yangon-framework/core"

// EXPORTING AS DEFAULT IS VERY IMPORTANT
export default class Ping {
    @Command("Reply with a pong")
    ping(
        ctx: CommandInteraction
    ) {
        ctx.createMessage("pong!")
    }
}
```

Wait that's it?

Yes! We only need those that piece of code to get a command working. However, this is the same for most frameworks. Where Yangon really shines is at its ability to easily add options. Let's look at another command with more complications. A say command which repeats what the user has inputted.

```ts
import { CommandInteraction } from "eris"
import { Command, Option, StringOption } from "@yangon-framework/core"

// EXPORTING AS DEFAULT IS VERY IMPORTANT
export default class SayCommand {
    @Command("Repeat something from the bot")
    say(
        ctx: CommandInteraction,
        @Option("What content to repeat", true /* whether the option is required or not */)
        content: StringOption
    ) {
        ctx.createMessage(content.value)
    }
}
```

Here, instead of specifying metadata for the option, it is simply an argument inside our function which is picked up by Yangon! This way, we are able to organize our commands better by integrating it with TypeScript.