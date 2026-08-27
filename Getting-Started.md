<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Getting Started</h1>
<h2>Prerequisites</h2>
<ul>
<li><strong>MySQL</strong> and <strong>Redis</strong> running locally.</li>
<li>Java 17.</li>
</ul>
<h2>Environment Setup</h2>
<p>The project strictly enforces environment separation and defaults to the <code>local</code> profile. Inject your local secrets via IDE environment variables or your terminal:</p>
<ul>
<li><code>DB_LOCAL_USER</code></li>
<li><code>DB_LOCAL_PASSWORD</code></li>
<li><code>JWT_SECRET_LOCAL</code></li>
</ul>
<blockquote>
<p>Default fallbacks for DB credentials are set to <code>root</code> for seamless onboarding, but the JWT secret <strong>must</strong> be provided explicitly — there's no fallback for it.</p>
</blockquote>
<h2>Running the App</h2>
<p>Run via your IDE with <code>Active profiles: local</code> set, or with Maven:</p>
<pre><code class="language-bash">mvn spring-boot:run -Dspring-boot.run.profiles=local
</code></pre>
<p>Database schema creation and initial test data (users, roles) are handled automatically on startup via Flyway migrations — no manual seeding needed.</p>
<h2>Running Tests</h2>
<pre><code class="language-bash">mvn test
</code></pre>
<p>Testcontainers automatically intercepts the run, spins up ephemeral MySQL and Redis containers, runs the full suite, and tears them down — zero manual configuration required.</p>
<h2>Authenticating via Postman</h2>
<ol>
<li><code>POST</code> to <code>/api/v1/auth/login</code> with your credentials (admin or regular user).</li>
<li>Copy the JWT from the response.</li>
<li>On subsequent requests, set the <strong>Authorization</strong> tab to <strong>Bearer Token</strong> and paste it in.</li>
</ol>
<h3>Access Levels</h3>

Role | Access
-- | --
ROLE_ADMIN | Full access to flight management (POST, PUT, DELETE on /api/v1/flights).
ROLE_USER | Can retrieve flights and manage their own bookings (POST on /api/v1/reservations).


<h2>CI/CD</h2>
<p>Every pull request triggers a GitHub Actions workflow that provisions an ephemeral environment, compiles the app, and runs the entire Testcontainers suite — a quality gate against regressions before merge.</p></body></html><!--EndFragment-->
</body>
</html>