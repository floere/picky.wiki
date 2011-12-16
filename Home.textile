h1. Picky Wiki

Welcome to the Picky Wicky *cough* Wiki!

Picky is a really _easy to use_ and _fast_ Ruby search engine that helps your users _find what they are looking for_.

h2. Where to go from here?

[[The official introductory page|http://florianhanke.com/picky/]]
[[The one page documentation|http://florianhanke.com/picky/documentation.html]]
[[FAQ]]
"IRC":http://webchat.freenode.net/ #picky
[[Contributions and Contributors]]
[[Roadmap]]
[[Wishlist]]

h3. Caveats

[[A note on index reloading and realtime indexes]]

h3. Configuring the server

[[Indexing|Indexing Configuration]] defines how data is indexed.
&nbsp;&nbsp;[[Character Substitution|Charactersubstituters-configuration]] replaces e.g. "ö" with "oe".
[[Indexes|Index Configuration]] hold the data.
&nbsp;&nbsp;[[Sources|Sources Configuration]] tell Picky where to get the data.
&nbsp;&nbsp;[[Categories|Categories Configuration]] categorize parts of the data.
[[Searching|Searching Configuration]] defines how to handle a query text.
&nbsp;&nbsp;[[Character Substitution|Charactersubstituters-configuration]] replaces e.g. "ñ" with "n".
[[Searches|Searches Configuration]] offer a search interface on one or more indexes.
[[Routing|Routing Configuration]] maps URLs to queries.

[[Configuration Examples]] to get an idea how it's done.

[[MongoMapper Example]] to see how to set up Picky to use with MongoMapper/MongoDB.

h3. Configuring the client

Note: For now, see the instructions at "http://localhost:3000/configure":http://localhost:3000/configure in the scaffolding client.
[[The Rails/Sinatra etc. client|Client]]
[[Client Configuration]]
[[JS Frontend Configuration]]

h3. The results

[[Format and Structure|Results Format and Structure]] of the Picky JSON.

h3. Extending and contributing to Picky

[[Adding a Source|Contributing Sources]] of data.
[[Adding a Character Substituter|Contributing CharacterSubstituters]] that replaces single characters.

[[Feature Philosophy]]

h3. Performance Tips

[[Best Practices Setup]]
[[Indexing Performance]]