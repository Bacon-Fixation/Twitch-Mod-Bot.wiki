# Custom Command Template
welcome to Copy the Following Example to start making a command 
create a `.ts` file in the `./lib/commands/` folder, the file name should match the `name` parameter inside the file 
for example, `custom-command.ts` would have a `name` of `custom-command`
```ts
import { MessageData } from "./../../utils/twitchAPI-types";
import { TwitchBot } from "./../../../extendedClient";
import * as commands from "../../misc/commands";

module.exports = {
  name: "custom-command",                                           // file name without the .ts
  category: "basic",                                                // the folder its in (Options: "basic", "channel", "utility")
  description: "This is a description of my awesome new command",   // Description of what the command does
  aliases: ["cstm-cmd", "cmds"],                                    // other names to trigger this command
  botRequires: "mod",                                               // If the Bot needs to elevated privileges to run a command
  access: "everyone",                                               // Who can use the command, default is "everyone" (Options: "mod", "vip", "bot-owner", "broadcaster")
  usage: "<command-input>",                                         // (Optional) Give a general idea of how the command would work
  example: "^custom-command",                                       // (Optional) Give an example of the command being used
  cooldown: 4,                                                      // How often can this command be executed
  execute(client: TwitchBot, msg: MessageData, utils) {             
    let text = `Available Commands: ${client.knownCommands.join(", ")}`;

    if (msg.args?.length) {
      const commandName = msg.args[0].toLowerCase();
      const command = commands.getCommand(client, commandName);

      if (command && client.knownCommands.includes(command.name)) {
        text = `${command.name}${
          command.aliases.length ? ` (${command.aliases.join(", ")})` : ""
        } - ${command.description}, Cooldown: ${
          command.cooldown ?? "0"
        }s, Access: ${command.access ?? `Everyone`}`;
      }
    }

    return msg.send(text, true);
  },
};
```