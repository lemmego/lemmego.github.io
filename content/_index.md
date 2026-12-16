---
title: Lemmego
layout: home
toc: false

headline: The full-stack Go framework for shipping web apps.
subtitle: >-
  Start with a working Go application, then build with routing, data, auth,
  background jobs, and frontend integrations that fit your stack.
install:
  - label: macOS / Linux
    prompt: "$"
    command: curl -fsSL https://get.lemmego.org | sh
  - label: Windows
    prompt: "PS>"
    command: irm https://get.lemmego.org/ps1 | iex
actions:
  - text: Start a project
    link: /docs/quick-start
    primary: true
  - text: Read the docs
    link: /docs/prologue
---

<div class="home-story">
<section class="home-intro" aria-labelledby="home-intro-title">
  <div class="home-intro-copy">
    <p class="home-eyebrow">One framework. Your stack.</p>
    <h2 id="home-intro-title">From first route to a working app.</h2>
    <p>Scaffold a real project, add the parts your app needs, and keep your business logic in Go.</p>
  </div>
  <div class="home-terminal" aria-label="Lemmego project setup">
    <div class="terminal-bar"><span></span><span></span><span></span><b>new project</b></div>
    <pre><code><i>$</i> lemmego new storefront
<span class="terminal-dim">✓</span> Project created
<span class="terminal-dim">✓</span> Dependencies installed
<span class="terminal-dim">✓</span> Ready to run
<i>$</i> cd storefront
<i>$</i> lemmego dev
<span class="terminal-live">Listening at http://localhost:1490</span></code></pre>
  </div>
</section>

<section class="home-capabilities" aria-labelledby="capabilities-title">
  <div class="home-section-heading">
    <p class="home-eyebrow">The pieces of a web app</p>
    <h2 id="capabilities-title">Start with the hard parts connected.</h2>
  </div>
  <div class="capability-grid">
    <article class="capability-card"><span class="capability-index">01</span><h3>HTTP and validation</h3><p>Route requests, group middleware, validate typed inputs, and return JSON or rendered pages.</p></article>
    <article class="capability-card"><span class="capability-index">02</span><h3>Data and migrations</h3><p>Use generic queries, relationships, and schema migrations across PostgreSQL, MySQL, and SQLite.</p></article>
    <article class="capability-card"><span class="capability-index">03</span><h3>Auth and background work</h3><p>Add sessions, credentials, queues, scheduled jobs, and access controls through framework modules.</p></article>
    <article class="capability-card"><span class="capability-index">04</span><h3>Your frontend</h3><p>Build with React or Vue through Inertia, type-safe Templ components, or Go templates.</p></article>
  </div>
</section>

<section class="home-code" aria-labelledby="code-title">
  <div class="home-code-copy">
    <p class="home-eyebrow">Go stays in control</p>
    <h2 id="code-title">Handlers read like Go.</h2>
    <p>One request context carries inputs and responses. Return an error and let the framework map it to the right response.</p>
    <a class="home-text-link" href="/docs/http/request-handling">Read about request handling <span aria-hidden="true">↗</span></a>
  </div>
  <div class="code-carousel" data-code-carousel role="region" aria-roledescription="carousel" aria-label="A Lemmego app, step by step">
    <div class="code-slides" aria-live="off">
      <section class="code-slide" data-code-slide aria-roledescription="slide" aria-label="Step 1 of 4: Define routes">
        <div class="code-slide-meta"><span>01 / 04</span><strong>Define routes</strong></div>
        <pre class="code-window"><code><span class="code-comment">// internal/routes/web.go</span>
<span class="code-keyword">func</span> WebRoutes(a app.App) {
    r := a.Router()
    r.Get(<span class="code-string">"/articles"</span>, handlers.ArticleIndex)
    r.Post(<span class="code-string">"/articles"</span>, handlers.ArticleStore)
}</code></pre>
      </section>
      <section class="code-slide" data-code-slide aria-roledescription="slide" aria-label="Step 2 of 4: Validate input" hidden>
        <div class="code-slide-meta"><span>02 / 04</span><strong>Validate input</strong></div>
        <pre class="code-window"><code><span class="code-comment">// internal/inputs/article.go</span>
<span class="code-keyword">type</span> CreateArticleInput <span class="code-keyword">struct</span> {
    Title <span class="code-keyword">string</span> <span class="code-string">`json:"title" form:"title"`</span>
}
<span class="code-keyword">func</span> (i *CreateArticleInput) Validate(c app.Context) <span class="code-keyword">error</span> {
    v := c.Validator()
    v.Field(<span class="code-string">"title"</span>, i.Title).Required().Max(<span class="code-literal">255</span>)
    <span class="code-keyword">return</span> v.Validate()
}</code></pre>
      </section>
      <section class="code-slide" data-code-slide aria-roledescription="slide" aria-label="Step 3 of 4: Query typed data" hidden>
        <div class="code-slide-meta"><span>03 / 04</span><strong>Query typed data</strong></div>
        <pre class="code-window"><code><span class="code-comment">// returns []Article</span>
articles, err := db.Model[models.Article]().
    Where(orm.Eq(<span class="code-string">"status"</span>, <span class="code-string">"published"</span>)).
    OrderBy(orm.Desc(<span class="code-string">"created_at"</span>)).
    Limit(<span class="code-literal">20</span>).
    All(ctx)
<span class="code-keyword">if</span> err != <span class="code-literal">nil</span> {
    <span class="code-keyword">return</span> err
}</code></pre>
      </section>
      <section class="code-slide" data-code-slide aria-roledescription="slide" aria-label="Step 4 of 4: Dispatch background work" hidden>
        <div class="code-slide-meta"><span>04 / 04</span><strong>Dispatch background work</strong></div>
        <pre class="code-window"><code>err := queue.Dispatch(c.RequestContext(), &amp;jobs.SendEmail{
    Email: user.Email,
    UserID: user.ID,
})
<span class="code-keyword">if</span> err != <span class="code-literal">nil</span> {
    <span class="code-keyword">return</span> err
}
<span class="code-keyword">return</span> c.JSON(app.M{<span class="code-string">"queued"</span>: <span class="code-literal">true</span>})</code></pre>
      </section>
    </div>
    <div class="code-carousel-controls">
      <button type="button" data-code-prev aria-label="Show previous code example">←</button>
      <button type="button" data-code-next aria-label="Show next code example">→</button>
      <button type="button" data-code-toggle aria-pressed="true">Pause examples</button>
    </div>
  </div>
</section>

<section class="home-modules" aria-labelledby="modules-title">
  <div class="home-section-heading">
    <p class="home-eyebrow">Built to fit your application</p>
    <h2 id="modules-title">Use the modules you need.</h2>
    <p>Each capability is a Go package behind a provider seam. Add it, replace it, or keep using the tools your team already knows.</p>
  </div>
  <div class="module-groups">
    <div><h3>Core</h3><p>Routing · CLI · Validation · Sessions</p></div>
    <div><h3>Data</h3><p>ORM · Migrations · Search · Cache</p></div>
    <div><h3>Application</h3><p>Auth · OAuth2 · Payments · Notifications</p></div>
    <div><h3>Delivery</h3><p>Queues · Mail · Broadcast · File storage</p></div>
    <div><h3>Frontend</h3><p>Inertia · Templ · Go templates · SEO</p></div>
    <div><h3>Testing and operations</h3><p>App tests · Logging · Observability · MCP</p></div>
  </div>
  <a class="home-text-link" href="/docs/">See all framework packages <span aria-hidden="true">↗</span></a>
</section>

<section class="home-close" aria-labelledby="close-title">
  <p class="home-eyebrow">Your next app starts here</p>
  <h2 id="close-title">Create a Go project with Lemmego.</h2>
  <div class="home-close-actions">
    <a class="btn-primary" href="/docs/quick-start">Start a project</a>
    <a class="btn-outline" href="https://github.com/lemmego/lemmego">View the source</a>
  </div>
</section>
</div>
