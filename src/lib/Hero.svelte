<script>
  import { onMount } from "svelte";

  let visible = false;
  let matrixChars = [];

  // Generate matrix rain columns
  onMount(() => {
    visible = true;

    // Create matrix rain effect
    const chars =
      "01アイウエオカキクケコサシスセソタチツテトナニヌネノハヒフヘホマミムメモヤユヨラリルレロワヲン";
    const columns = Math.floor(window.innerWidth / 20);

    for (let i = 0; i < columns; i++) {
      matrixChars.push({
        x: i * 20,
        chars: Array(30)
          .fill(0)
          .map(() => chars[Math.floor(Math.random() * chars.length)]),
        speed: 0.5 + Math.random() * 1.5,
        delay: Math.random() * 5,
      });
    }
    matrixChars = matrixChars;
  });
</script>

<section class="hero" class:visible>
  <!-- Matrix Rain Background -->
  <div class="hero-bg">
    <div class="matrix-rain">
      {#each matrixChars as column, i}
        <div
          class="matrix-column"
          style="left: {column.x}px; animation-duration: {column.speed +
            8}s; animation-delay: {column.delay}s;"
        >
          {#each column.chars as char}
            <span>{char}</span>
          {/each}
        </div>
      {/each}
    </div>
    <div class="grid-overlay"></div>
    <div class="crt-overlay"></div>
  </div>

  <div class="hero-content">
    <div class="hero-badge">
      <span class="status-dot"></span>
      <span>SYSTEM::ONLINE</span>
      <span class="cursor"></span>
    </div>

    <h1>
      <span class="prompt">&gt;</span> Val<span class="gradient-text"
        >Keyper</span
      >
      <br /><span class="subtitle">IN-MEMORY KEY-VALUE STORE</span>
    </h1>

    <p class="hero-description">
      <span class="comment">// </span>Blazing-fast Redis-compatible datastore
      built in Go. Persistence, replication, streams, and transactions out of
      the box.
    </p>

    <div class="hero-actions">
      <a
        href="https://github.com/koul1sh/valkeyper"
        target="_blank"
        rel="noopener"
        class="btn btn-primary"
      >
        <svg width="20" height="20" viewBox="0 0 24 24" fill="currentColor">
          <path
            d="M12 0C5.374 0 0 5.373 0 12c0 5.302 3.438 9.8 8.207 11.387.599.111.793-.261.793-.577v-2.234c-3.338.726-4.033-1.416-4.033-1.416-.546-1.387-1.333-1.756-1.333-1.756-1.089-.745.083-.729.083-.729 1.205.084 1.839 1.237 1.839 1.237 1.07 1.834 2.807 1.304 3.492.997.107-.775.418-1.305.762-1.604-2.665-.305-5.467-1.334-5.467-5.931 0-1.311.469-2.381 1.236-3.221-.124-.303-.535-1.524.117-3.176 0 0 1.008-.322 3.301 1.23A11.509 11.509 0 0112 5.803c1.02.005 2.047.138 3.006.404 2.291-1.552 3.297-1.23 3.297-1.23.653 1.653.242 2.874.118 3.176.77.84 1.235 1.911 1.235 3.221 0 4.609-2.807 5.624-5.479 5.921.43.372.823 1.102.823 2.222v3.293c0 .319.192.694.801.576C20.566 21.797 24 17.3 24 12c0-6.627-5.373-12-12-12z"
          />
        </svg>
        [CLONE REPO]
      </a>
      <a href="#quick-start" class="btn btn-secondary">
        [VIEW DOCS]
        <svg
          width="16"
          height="16"
          viewBox="0 0 24 24"
          fill="none"
          stroke="currentColor"
          stroke-width="2"
        >
          <path d="M7 17L17 7M17 7H7M17 7V17" />
        </svg>
      </a>
    </div>

    <!-- Terminal Code Preview -->
    <div class="hero-terminal terminal-window">
      <div class="terminal-header">
        <div class="terminal-buttons">
          <span></span><span></span><span></span>
        </div>
        <span class="terminal-title">valkeyper@localhost ~ redis-cli</span>
      </div>
      <div class="terminal-body">
        <div class="code-block">
          <pre><span class="comment"># Connect to ValKeyper</span>
<span class="command">$</span> redis-cli -p 6379

<span class="command">127.0.0.1:6379&gt;</span> <span class="keyword">SET</span
            > <span class="string">session:user1</span> "active"
<span class="string">OK</span>

<span class="command">127.0.0.1:6379&gt;</span> <span class="keyword"
              >EXPIRE</span
            > <span class="string">session:user1</span> 3600
<span class="string">(integer) 1</span>

<span class="command">127.0.0.1:6379&gt;</span> <span class="keyword">GET</span
            > <span class="string">session:user1</span>
<span class="string">"active"</span><span class="cursor"></span></pre>
        </div>
      </div>
    </div>
  </div>
</section>

<style>
  .hero {
    position: relative;
    min-height: 100vh;
    display: flex;
    align-items: center;
    justify-content: center;
    padding: 6rem 2rem;
    overflow: hidden;
    background: var(--bg-primary);
  }

  .hero-bg {
    position: absolute;
    inset: 0;
    overflow: hidden;
    z-index: 0;
  }

  /* Matrix Rain Effect */
  .matrix-rain {
    position: absolute;
    inset: 0;
    overflow: hidden;
  }

  .matrix-column {
    position: absolute;
    top: -100%;
    display: flex;
    flex-direction: column;
    animation: matrix-fall linear infinite;
    font-family: "IBM Plex Mono", monospace;
    font-size: 14px;
    line-height: 20px;
  }

  .matrix-column span {
    color: var(--accent-green);
    opacity: 0.15;
    text-shadow: 0 0 8px rgba(0, 255, 65, 0.5);
  }

  .matrix-column span:first-child {
    color: #ffffff;
    opacity: 0.8;
    text-shadow: 0 0 15px rgba(255, 255, 255, 0.8);
  }

  @keyframes matrix-fall {
    0% {
      transform: translateY(-100%);
    }
    100% {
      transform: translateY(200vh);
    }
  }

  .grid-overlay {
    position: absolute;
    inset: 0;
    background-image: linear-gradient(
        rgba(0, 255, 65, 0.02) 1px,
        transparent 1px
      ),
      linear-gradient(90deg, rgba(0, 255, 65, 0.02) 1px, transparent 1px);
    background-size: 50px 50px;
  }

  .crt-overlay {
    position: absolute;
    inset: 0;
    background: radial-gradient(
      ellipse at center,
      transparent 0%,
      rgba(0, 0, 0, 0.15) 70%,
      rgba(0, 0, 0, 0.4) 100%
    );
    pointer-events: none;
  }

  .hero-content {
    position: relative;
    z-index: 1;
    max-width: 900px;
    text-align: center;
    opacity: 0;
    transform: translateY(30px);
    transition: all 0.8s cubic-bezier(0.16, 1, 0.3, 1);
  }

  .hero.visible .hero-content {
    opacity: 1;
    transform: translateY(0);
  }

  .hero-badge {
    display: inline-flex;
    align-items: center;
    gap: 0.5rem;
    padding: 0.5rem 1rem;
    background: var(--bg-card);
    border: var(--border-terminal);
    font-size: 0.8rem;
    font-weight: 500;
    color: var(--accent-green);
    margin-bottom: 2rem;
    text-transform: uppercase;
    letter-spacing: 0.1em;
    animation: pulse-glow 3s ease-in-out infinite;
  }

  .hero h1 {
    margin-bottom: 1.5rem;
    line-height: 1.3;
  }

  .prompt {
    color: var(--accent-amber);
    text-shadow: var(--glow-amber);
  }

  .subtitle {
    font-size: clamp(0.9rem, 2vw, 1.2rem);
    color: var(--text-muted);
    letter-spacing: 0.2em;
    text-shadow: none;
  }

  .hero-description {
    font-size: 1.1rem;
    max-width: 650px;
    margin: 0 auto 2.5rem;
  }

  .comment {
    color: var(--text-dim);
  }

  .hero-actions {
    display: flex;
    gap: 1rem;
    justify-content: center;
    flex-wrap: wrap;
    margin-bottom: 4rem;
  }

  .hero-terminal {
    max-width: 650px;
    margin: 0 auto;
    text-align: left;
    animation: flicker 10s ease-in-out infinite;
  }

  .terminal-body {
    padding: 0;
  }

  .terminal-body .code-block {
    border: none;
    border-radius: 0;
    background: transparent;
  }

  @keyframes pulse-glow {
    0%,
    100% {
      box-shadow: 0 0 5px rgba(0, 255, 65, 0.3);
    }
    50% {
      box-shadow:
        0 0 20px rgba(0, 255, 65, 0.6),
        0 0 40px rgba(0, 255, 65, 0.3);
    }
  }

  @keyframes flicker {
    0%,
    100% {
      opacity: 1;
    }
    92% {
      opacity: 1;
    }
    93% {
      opacity: 0.9;
    }
    94% {
      opacity: 1;
    }
    95% {
      opacity: 0.85;
    }
    96% {
      opacity: 1;
    }
  }

  @media (max-width: 768px) {
    .hero {
      padding: 4rem 1rem;
      min-height: auto;
    }

    .hero-description {
      font-size: 1rem;
    }

    .hero-actions {
      flex-direction: column;
      align-items: center;
    }

    .btn {
      width: 100%;
      max-width: 280px;
    }

    .matrix-column {
      display: none;
    }
  }
</style>
