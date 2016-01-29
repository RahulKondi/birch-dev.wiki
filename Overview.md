Copy core.js from Scrollback, specifically bus inside it. It uses a node module called ebus.

What the IRC module must do
===========================

1. Managing configurations related to various IRC networks. (Freenode, Quakenet etc.) Make a file irc-config.js which contains the info related to these.

2. Managing IRC channels associated with various Scrollback rooms. For each room, add a Scrollback bot to the channel which will listen on the channel activity. Implement invite/kick functionality on the bot so that channel admins have control of the bot’s presence there. Make sure kicked bots don’t try to reconnect, but if a bot accidentally disconnects, DO try to reconnect. Listen on `bus.on('statechange')`, and in that event, if rooms have been modified (type = constants.TYPE_ROOM), then add or remove the bot as required.

To do later: Handle Netsplits. This is hard.

3. When users come online in a Scrollback room, create a new connection for that user to the network and channel associated with that room. Attempt to take an IRC nickname as per the user’s Scrollback username, if that is not possible (already taken on the IRC network) try adding 1, 2, 3... at the end until you find some nickname that works.

4. When users join the IRC channel, create new “related users” in the Scrollback room so that the Scrollback “people list” shows those users. Remember that they are not Scrollback users, just IRC users. If the name is already taken on Scrollback, add 1, 2, 3 etc. at the end.

5. Keep track of all these connections and users. For each Scrollback user, remember the connection, which channels on IRC they have joined, which are the corresponding Scrollback rooms, what their IRC nickname is, what their Scrollback username is, etc. For each IRC user, remember their Scrollback and IRC nicknames, room and channel.

6. When someone says something in the Scrollback room, send it to IRC through the user’s OWN connection so people on IRC see that the message came from him/her.

7. When someone says something in IRC, listen to it using the Scrollback bot, and then send it into Scrollback using `bus.emit()`.

8. When Scrollback users leave a room, part them from the IRC channel. If they are no longer connected to any channels in that network, disconnect them from the network. When IRC users part the channel, remove them from the Scrollback room. When a Scrollback user is kicked, handle that.

9. When the bot is unable to connect to a network, is disconnected from a network, is banned from a channel, is kicked from a channel etc., do an error log so that an email is sent to Scrollback admins.

