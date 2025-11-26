<!DOCTYPE html>
<html lang="en">
<body>
  <h1>System Architecture Overview</h1>
  <p>
    This project follows a <strong>Modular MVC Architecture</strong> enhanced with a
    <strong>Use-Case (Service) Layer</strong>, inspired by the ECB (Entity–Control–Boundary) pattern.
    This structure provides <strong>clean separation of concerns</strong>, <strong>testability</strong>, and
    <strong>future scalability</strong>.
  </p>

  <hr>

  <h2>1. Architectural Pattern Used</h2>
  <h3>Modular MVC with Use-Case/Service Layer (MVC + ECB Hybrid)</h3>
  <p>
    The system is built on top of the classic <strong>Model–View–Controller (MVC)</strong> pattern, with an additional
    <strong>Use-case/Service layer</strong> to separate business rules from controllers.
  </p>
  <p>This hybrid approach allows:</p>
  <ul>
    <li>Clean routing</li>
    <li>Thin, readable controllers</li>
    <li>Centralized business logic</li>
    <li>Reusable service functions</li>
    <li>Database logic isolated inside models</li>
    <li>Easy scaling into microservices or CQRS in future versions</li>
  </ul>

  <hr>

  <h2>2. Why This Architecture Is Used</h2>

  <h3>Clear Separation of Responsibilities</h3>
  <p>Each layer has one focused job:</p>
  <ul>
    <li><strong>Model</strong> → Data and database operations</li>
    <li><strong>View</strong> → Frontend UI (HTML/CSS)</li>
    <li><strong>Controller</strong> → Handles HTTP requests and responses</li>
    <li><strong>Service (Use-Case)</strong> → Core application rules</li>
    <li><strong>Route</strong> → Maps URLs to controller actions</li>
  </ul>
  <p>This keeps code clean, readable, and maintainable.</p>

  <h3>Scalable for Future Features</h3>
  <p>The project may expand to include:</p>
  <ul>
    <li>Tutor ranking algorithm</li>
    <li>Real-time chat</li>
    <li>Notifications</li>
    <li>Admin panel</li>
    <li>Payment integration</li>
  </ul>
  <p>The MVC + Use-case separation ensures the system remains stable as these features are added.</p>

  <h3>Easy Unit Testing</h3>
  <p>
    The <strong>service layer</strong> allows isolated testing (Jest) without needing controllers or HTTP calls.
  </p>

  <h3>Avoids “Fat Controllers”</h3>
  <p>All logic goes into services instead of controllers, keeping controllers thin and simple.</p>

  <hr>

  <h2>3. Architecture Components</h2>
  <p>Below is a breakdown of each part of the architecture.</p>

  <h3>3.1 Models (M)</h3>
  <p>
    Models represent <strong>data entities</strong> and handle <strong>database interactions</strong>.
  </p>
  <p>In this project, main models include:</p>
  <ul>
    <li><code>User</code></li>
    <li><code>Tuition</code></li>
    <li><code>Application</code></li>
  </ul>
  <p><strong>Responsibilities:</strong></p>
  <ul>
    <li>Define data schema</li>
    <li>Validate database fields</li>
    <li>Perform CRUD operations</li>
    <li>No business logic</li>
  </ul>
  <p>Example Actions:</p>
  <ul>
    <li><code>User.create()</code></li>
    <li><code>Tuition.findByLocation()</code></li>
  </ul>

  <h3>3.2 Views (V)</h3>
  <p>Views represent the <strong>frontend UI</strong> served to users:</p>
  <ul>
    <li>HTML pages</li>
    <li>CSS for styling</li>
    <li>Client-side JS (if any)</li>
  </ul>
  <p>Examples:</p>
  <ul>
    <li><code>login.html</code></li>
    <li><code>tuition-list.html</code></li>
    <li><code>post-tuition.html</code></li>
  </ul>
  <blockquote>
    Views in this project are served as <strong>static assets</strong> via Express.
  </blockquote>

  <h3>3.3 Controllers (C)</h3>
  <p>
    Controllers handle <strong>incoming HTTP requests</strong> and <strong>send responses</strong>.
  </p>
  <p>They do not contain business logic.</p>
  <p><strong>Responsibilities:</strong></p>
  <ul>
    <li>Receive route request</li>
    <li>Validate input format</li>
    <li>Call service (use-case) function</li>
    <li>Send JSON/HTML response</li>
  </ul>
  <p>Example:</p>
  <pre><code>async function createTuition(req, res) {
  const data = req.body;
  const result = await tuitionService.postTuition(data);
  res.json(result);
}
</code></pre>

  <h3>3.4 Use-Case / Service Layer (ECB “Control”)</h3>
  <p>This is the core intelligence of the system.</p>
  <p>
    Each feature has its own <strong>service function</strong>, which performs all rules and conditions.
  </p>
  <p>Examples:</p>
  <ul>
    <li><code>postTuition()</code></li>
    <li><code>applyForTuition()</code></li>
    <li><code>shortlistTutor()</code></li>
    <li><code>hireTutor()</code></li>
    <li><code>filterTuitions()</code></li>
  </ul>
  <p><strong>Responsibilities:</strong></p>
  <ul>
    <li>Enforce business rules</li>
    <li>Coordinate models</li>
    <li>Handle validation</li>
    <li>Throw errors for invalid actions</li>
    <li>Ensure consistency</li>
  </ul>
  <p>Benefits:</p>
  <ul>
    <li>Makes controllers thin</li>
    <li>Reusable logic</li>
    <li>Easy to test with Jest</li>
  </ul>

  <h3>3.5 Routes</h3>
  <p>
    Routes connect <strong>URLs</strong> to <strong>controller functions</strong>.
  </p>
  <p>Example:</p>
  <pre><code>POST /tuitions        → createTuition()
GET  /tuitions        → listTuitions()
POST /apply           → applyForTuition()
</code></pre>
  <p><strong>Responsibilities:</strong></p>
  <ul>
    <li>Define endpoints</li>
    <li>Map endpoints to controller functions</li>
  </ul>

  <hr>

  <h2>4. High-Level Architecture Diagram</h2>
  <pre><code>Browser / Client
        ↓
┌────────────────────┐
│       Routes        │
└────────────────────┘
        ↓
┌────────────────────┐
│     Controllers     │
└────────────────────┘
        ↓
┌────────────────────┐
│  Use-Cases/Services │  ← Business Logic (ECB)
└────────────────────┘
        ↓
┌────────────────────┐
│       Models        │
└────────────────────┘
        ↓
┌────────────────────┐
│    Database (DB)    │
└────────────────────┘
</code></pre>

  <hr>

  <h2>5. Testing Strategy</h2>
  <h3>Unit Testing Tool: Jest</h3>
  <p>Why Jest?</p>
  <ul>
    <li>Simple and fast</li>
    <li>Built-in mocks</li>
    <li>No extra setup required</li>
    <li>Perfect for testing service layer functions</li>
    <li>Large community support</li>
  </ul>

  <p>Example Test File:</p>
  <ul>
    <li><code>tests/tuitionService.test.js</code></li>
    <li><code>tests/authService.test.js</code></li>
  </ul>

  <hr>

  <h2>6. Folder Structure</h2>
  <pre><code>src/
├── models/
├── views/ (public/)
├── controllers/
├── routes/
├── services/
├── middlewares/
├── validators/
└── utils/
tests/
public/
</code></pre>

  <hr>

  <h2>7. Why This Architecture Is Best for the Project</h2>
  <ul>
    <li>Works perfectly with Node.js, Express, HTML, CSS</li>
    <li>Easy to onboard new developers</li>
    <li>Extensible for new features</li>
    <li>Supports clean unit testing</li>
    <li>Prevents code duplication</li>
    <li>Prevents controller bloat</li>
    <li>Maintains long-term stability</li>
  </ul>
</body>
</html>
