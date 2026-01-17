<script>
  import { onMount } from 'svelte';
  
  let visible = false;
  
  onMount(() => {
    visible = true;
  });
</script>

<section class="hero" class:visible>
  <!-- Animated Background -->
  <div class="hero-bg">
    <div class="orb orb-1"></div>
    <div class="orb orb-2"></div>
    <div class="orb orb-3"></div>
    <div class="grid-pattern"></div>
  </div>
  
  <div class="hero-content">
    <div class="hero-badge">
      <span class="badge-icon">⚡</span>
      <span>Redis-Compatible In-Memory Store</span>
    </div>
    
    <h1>
      The Modern <span class="gradient-text">Key-Value Store</span> 
      <br />for High-Performance Apps
    </h1>
    
    <p class="hero-description">
      ValKeyper is a blazing-fast in-memory datastore built in Go. Drop-in Redis replacement 
      with persistence, replication, streams, and transactions out of the box.
    </p>
    
    <div class="hero-actions">
      <a href="https://github.com/koul1sh/valkeyper" target="_blank" rel="noopener" class="btn btn-primary">
        <svg width="20" height="20" viewBox="0 0 24 24" fill="currentColor">
          <path d="M12 0C5.374 0 0 5.373 0 12c0 5.302 3.438 9.8 8.207 11.387.599.111.793-.261.793-.577v-2.234c-3.338.726-4.033-1.416-4.033-1.416-.546-1.387-1.333-1.756-1.333-1.756-1.089-.745.083-.729.083-.729 1.205.084 1.839 1.237 1.839 1.237 1.07 1.834 2.807 1.304 3.492.997.107-.775.418-1.305.762-1.604-2.665-.305-5.467-1.334-5.467-5.931 0-1.311.469-2.381 1.236-3.221-.124-.303-.535-1.524.117-3.176 0 0 1.008-.322 3.301 1.23A11.509 11.509 0 0112 5.803c1.02.005 2.047.138 3.006.404 2.291-1.552 3.297-1.23 3.297-1.23.653 1.653.242 2.874.118 3.176.77.84 1.235 1.911 1.235 3.221 0 4.609-2.807 5.624-5.479 5.921.43.372.823 1.102.823 2.222v3.293c0 .319.192.694.801.576C20.566 21.797 24 17.3 24 12c0-6.627-5.373-12-12-12z"/>
        </svg>
        Get Started
      </a>
      <a href="#quick-start" class="btn btn-secondary">
        View Documentation
        <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
          <path d="M7 17L17 7M17 7H7M17 7V17"/>
        </svg>
      </a>
    </div>
    
    <!-- Animated Code Preview -->
    <div class="hero-code">
      <div class="code-header">
        <div class="code-dots">
          <span></span><span></span><span></span>
        </div>
        <span class="code-title">redis-cli</span>
      </div>
      <div class="code-block">
        <pre><span class="comment"># Connect to ValKeyper</span>
<span class="command">$</span> redis-cli -p 6379

<span class="command">127.0.0.1:6379&gt;</span> <span class="keyword">SET</span> <span class="string">session:user1</span> "active"
<span class="string">OK</span>

<span class="command">127.0.0.1:6379&gt;</span> <span class="keyword">EXPIRE</span> <span class="string">session:user1</span> 3600
<span class="string">(integer) 1</span>

<span class="command">127.0.0.1:6379&gt;</span> <span class="keyword">GET</span> <span class="string">session:user1</span>
<span class="string">"active"</span></pre>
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
  }
  
  .hero-bg {
    position: absolute;
    inset: 0;
    overflow: hidden;
    z-index: 0;
  }
  
  .orb {
    position: absolute;
    border-radius: 50%;
    filter: blur(80px);
    opacity: 0.5;
    animation: float 8s ease-in-out infinite;
  }
  
  .orb-1 {
    width: 600px;
    height: 600px;
    background: linear-gradient(135deg, rgba(34, 211, 238, 0.4), rgba(168, 85, 247, 0.2));
    top: -200px;
    right: -100px;
    animation-delay: 0s;
  }
  
  .orb-2 {
    width: 400px;
    height: 400px;
    background: linear-gradient(135deg, rgba(168, 85, 247, 0.3), rgba(236, 72, 153, 0.2));
    bottom: -100px;
    left: -100px;
    animation-delay: -3s;
  }
  
  .orb-3 {
    width: 300px;
    height: 300px;
    background: linear-gradient(135deg, rgba(59, 130, 246, 0.3), rgba(34, 211, 238, 0.2));
    top: 40%;
    left: 30%;
    animation-delay: -5s;
  }
  
  .grid-pattern {
    position: absolute;
    inset: 0;
    background-image: 
      linear-gradient(rgba(255,255,255,0.02) 1px, transparent 1px),
      linear-gradient(90deg, rgba(255,255,255,0.02) 1px, transparent 1px);
    background-size: 60px 60px;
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
    background: rgba(34, 211, 238, 0.1);
    border: 1px solid rgba(34, 211, 238, 0.3);
    border-radius: 100px;
    font-size: 0.875rem;
    font-weight: 500;
    color: var(--accent-cyan);
    margin-bottom: 2rem;
  }
  
  .badge-icon {
    font-size: 1rem;
  }
  
  .hero h1 {
    margin-bottom: 1.5rem;
  }
  
  .hero-description {
    font-size: 1.25rem;
    max-width: 650px;
    margin: 0 auto 2.5rem;
  }
  
  .hero-actions {
    display: flex;
    gap: 1rem;
    justify-content: center;
    flex-wrap: wrap;
    margin-bottom: 4rem;
  }
  
  .hero-code {
    max-width: 600px;
    margin: 0 auto;
    border-radius: var(--radius-lg);
    overflow: hidden;
    background: var(--bg-secondary);
    border: 1px solid var(--glass-border);
    text-align: left;
    box-shadow: 0 25px 50px -12px rgba(0, 0, 0, 0.5);
  }
  
  .code-header {
    display: flex;
    align-items: center;
    gap: 1rem;
    padding: 0.75rem 1rem;
    background: var(--bg-tertiary);
    border-bottom: 1px solid var(--glass-border);
  }
  
  .code-dots {
    display: flex;
    gap: 6px;
  }
  
  .code-dots span {
    width: 12px;
    height: 12px;
    border-radius: 50%;
  }
  
  .code-dots span:nth-child(1) { background: #ff5f57; }
  .code-dots span:nth-child(2) { background: #febc2e; }
  .code-dots span:nth-child(3) { background: #28c840; }
  
  .code-title {
    font-size: 0.8rem;
    color: var(--text-muted);
    font-family: 'JetBrains Mono', monospace;
  }
  
  .hero-code .code-block {
    border: none;
    border-radius: 0;
    background: transparent;
  }
  
  @keyframes float {
    0%, 100% { transform: translateY(0) rotate(0deg); }
    50% { transform: translateY(-30px) rotate(3deg); }
  }
  
  @media (max-width: 768px) {
    .hero {
      padding: 4rem 1rem;
      min-height: auto;
    }
    
    .hero-description {
      font-size: 1.1rem;
    }
    
    .hero-actions {
      flex-direction: column;
      align-items: center;
    }
    
    .btn {
      width: 100%;
      max-width: 280px;
    }
  }
</style>
