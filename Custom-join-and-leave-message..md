<h2>Usage</h2>

You can set the join/leave message by doing `*welcomeset joinmsg <message>` or `*welcomeset leavemsg <message>`.

<h2>Guide</h2>

The join/leave message is replaced by the specified arguments.

<li> `{user.mention}` : it will mention the user when they join.</li>

<li> `{user}` : it will say the user's name when they join/leave.</li>

<li> `{guild.name}` : it will say the server's name when they join/leave.</li>

<li> `{members}` : it will say the servers membercount.</li>

<h2>Examples</h2>

Input: `Hey {user.mention}, welcome to {guild.name}! Read #rules!`\nOutput: `Hey @ETLegacy™#9999, welcome to my server! Read #rules!`