# Custom Command Template
welcome to Copy the Following Example to start making a command 
create a `.ts` file in the `./lib/commands/` folder, the file name should match the `name` parameter inside the file 
for example, `custom-command.ts` would have a `name` of `custom-command`
```ts
import { MessageData } from "./../../utils/twitchAPI-types";
import { TwitchBot } from "./../../../extendedClient";
import * as commands from "../../misc/commands";

module.exports = {
  name: "custom-command",                                           // File name without the .ts
  category: "basic",                                                // Folder its in (Options: "basic", "channel", "utility")
  description: "This is a description of my awesome new command",   // Description of what the command does
  aliases: ["cstm-cmd", "cmds"],                                    // Other names to trigger this command
  botRequires: "mod",                                               // If the Bot requires elevated privileges to execute this command
  access: "everyone",                                               // Who can use the command, default is "everyone" (Options: "mod", "vip", "bot-owner", "broadcaster")
  usage: "<command-input>",                                         // (Optional) Give a general idea of how the command would work
  example: "^custom-command",                                       // (Optional) Give an example of the command being used
  cooldown: 4,                                                      // How often can this command be executed
  execute(client: TwitchBot, msg: MessageData, utils) {             
  // Add your code here for your command  
  // "client' gives you access to Chat and Twitch API functions
  // "msg" the message details that triggered this command 
  // "utils" has a bunch of helpfull functions that can help writing custom easier
  
  // use "msg.send("your message")" to post messages in chat
  // if you want to replay to a user in chat use "msg.send("your message", true)"
  msg.send("Hello World!")

  },
};
```