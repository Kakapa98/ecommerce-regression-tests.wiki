<html>
<body>
<!--StartFragment--><html><head></head><body><h1>E-Commerce Regression Testing — Exercise</h1>
<h2>Scenario</h2>
<p>You are a QA Automation Engineer. Regression testing for an e-commerce app is currently manual, slow, and unreliable — bugs slip through when unrelated changes break existing functionality (e.g. a cart change silently breaks checkout).</p>
<p>Your task: build an automated regression suite that catches this kind of breakage. A CI pipeline is already set up in this repo to build the project and run your tests on every push/PR — your job is to write the tests so that pipeline passes.</p>
<h2>Application Under Test</h2>
<p><strong>SauceDemo</strong> — https://www.saucedemo.com/</p>
<pre><code>Username: standard_user
Password: secret_sauce
</code></pre>
<h2>Your Task</h2>
<p>Build a Playwright + C# + NUnit regression suite, following the Page Object Model, covering Login, Products, Cart, and Checkout. Automate it in GitHub Actions so every push runs the suite and reports pass/fail.</p>
<h2>Tech Stack</h2>
<p><code>C#</code> · <code>.NET</code> · <code>NUnit</code> · <code>Playwright</code> · <code>Git</code> · <code>GitHub Actions</code></p>
<h2>Required Project Structure</h2>
<pre><code>ecommerce-regression-tests/
├── Tests/
│   ├── LoginTests.cs
│   ├── ProductTests.cs
│   ├── CartTests.cs
│   └── CheckoutTests.cs
├── Pages/
│   ├── LoginPage.cs
│   ├── ProductsPage.cs
│   ├── CartPage.cs
│   └── CheckoutPage.cs
├── TestData/
│   └── TestData.cs
├── Utils/
│   └── TestBase.cs
├── .github/workflows/regression-tests.yml   ← already provided, do not edit
├── README.md
├── PROJECT.md
├── .gitignore
└── RegressionTests.csproj
</code></pre>
<p><strong>Rule:</strong> Tests describe <em>what</em> is being verified. Page Objects describe <em>how</em> the app is interacted with. Keep selectors and browser interaction out of test files.</p>
<h2>Test Coverage (~23 tests)</h2>

# | Area | Test
-- | -- | --
1 | Login | Valid login
2 | Login | Invalid username
3 | Login | Invalid password
4 | Login | Empty credentials
5 | Login | Logout
6 | Products | Products displayed after login
7 | Products | Open product details
8 | Products | Sort by name A–Z / Z–A / price low–high / high–low
9 | Products | Add product to cart
10 | Products | Add multiple products
11 | Products | Product info (name, price) correct
12 | Cart | View cart
13 | Cart | Product appears in cart
14 | Cart | Remove product
15 | Cart | Multiple products in cart
16 | Cart | Cart item count updates
17 | Cart | Continue shopping returns to products
18 | Checkout | Start checkout
19 | Checkout | Valid customer info accepted
20 | Checkout | Missing first name blocked
21 | Checkout | Missing last name blocked
22 | Checkout | Missing postal code blocked
23 | Checkout | Order summary correct
24 | Checkout | Complete order → confirmation shown


<p>Tag every test with <code>[Category("Regression")]</code> plus a functional category (<code>Login</code>, <code>Products</code>, <code>Cart</code>, <code>Checkout</code>). Mark the critical-path tests (login, add to cart, checkout, complete order) as your highest priority — these must always pass.</p>
<h2>Steps to Complete</h2>
<ol>
<li><strong>Fork/clone</strong> this repo.</li>
<li><strong>Explore</strong> SauceDemo manually — note the key flows and elements you'll automate.</li>
<li><strong>Scaffold</strong> the C# project; install NUnit and Playwright; confirm one sample test runs.</li>
<li><strong>Build Page Objects</strong> first (<code>LoginPage</code>, <code>ProductsPage</code>, <code>CartPage</code>, <code>CheckoutPage</code>).</li>
<li><strong>Automate tests one at a time</strong>, in order: Login → Products → Cart → Checkout. Run each before moving to the next.</li>
<li><strong>Tag tests</strong> with categories so the regression suite can be filtered.</li>
<li><strong>Push your changes</strong> — the pipeline is already configured and will run automatically on push/PR.</li>
<li><strong>Document a defect</strong>: intentionally break something (e.g. cart count logic), watch a test fail, log it as a bug report, fix it, and re-run the suite to confirm it's green again.</li>
<li><strong>Write the README</strong> covering: what the project is, tech used, how to run tests locally, and how CI works.</li>
</ol>
<h2>Running Tests Locally</h2>
<pre><code class="language-bash">dotnet test
dotnet test --filter "Category=Regression"
</code></pre>
<h2>Definition of Done</h2>
<ul>
<li>[ ] All ~23 tests implemented and passing</li>
<li>[ ] Page Object Model used throughout — no selectors inside test files</li>
<li>[ ] Tests are categorized and filterable</li>
<li>[ ] <code>dotnet test</code> runs clean locally</li>
<li>[ ] <strong>GitHub Actions pipeline shows a green check</strong> on your latest commit (pipeline is pre-built — you just need tests that pass)</li>
<li>[ ] One defect documented (found via a failing test, fixed, retested)</li>
<li>[ ] README explains setup, coverage, and how to run tests</li>
</ul>
<h2>How You'll Know You're Done</h2>
<p>Push your code, open the <strong>Actions</strong> tab on your GitHub repo, and confirm the <code>regression-tests</code> workflow run is green. That's your pass/fail signal — no pipeline run, no green check, not done.</p></body></html><!--EndFragment-->
</body>
</html>
