<script>
  const features = [
    {
      icon: "[DISK]",
      title: "Persistence",
      description:
        "Durable data storage with RDB file support. Your data survives restarts and crashes.",
      status: "ACTIVE",
    },
    {
      icon: "[SYNC]",
      title: "Replication",
      description:
        "Built-in master-slave replication for high availability and failover protection.",
      status: "ACTIVE",
    },
    {
      icon: "[STRM]",
      title: "Streams",
      description:
        "Event-driven data flows with XADD support. Perfect for real-time applications.",
      status: "ACTIVE",
    },
    {
      icon: "[EXEC]",
      title: "Transactions",
      description:
        "Atomic operations with MULTI/EXEC. Ensure data consistency across commands.",
      status: "ACTIVE",
    },
    {
      icon: "[TIME]",
      title: "TTL Support",
      description:
        "Set expiration times on keys with EXPIRE. Automatic cache invalidation built-in.",
      status: "ACTIVE",
    },
    {
      icon: "[CONN]",
      title: "Redis Compatible",
      description:
        "Works with redis-cli out of the box. Zero learning curve for Redis users.",
      status: "ACTIVE",
    },
  ];
</script>

<section class="features" id="features">
  <div class="container">
    <div class="section-title">
      <h2>SYSTEM.<span class="gradient-text">CAPABILITIES</span></h2>
      <p>// All modules operational. Performance metrics nominal.</p>
    </div>

    <div class="features-grid">
      {#each features as feature, i}
        <div class="feature-card terminal-window" style="--delay: {i * 0.1}s">
          <div class="terminal-header">
            <div class="terminal-buttons">
              <span></span><span></span><span></span>
            </div>
            <span class="terminal-title"
              >{feature.title.toLowerCase()}.module</span
            >
          </div>
          <div class="feature-content">
            <div class="feature-icon">
              <span>{feature.icon}</span>
            </div>
            <h3>{feature.title}</h3>
            <p>{feature.description}</p>
            <div class="feature-status">
              <span class="status-dot"></span>
              <span>STATUS: {feature.status}</span>
            </div>
          </div>
        </div>
      {/each}
    </div>
  </div>
</section>

<style>
  .features {
    padding: var(--section-padding);
    position: relative;
    background: var(--bg-secondary);
  }

  .features::before {
    content: "";
    position: absolute;
    inset: 0;
    background-image: linear-gradient(
        rgba(0, 255, 65, 0.015) 1px,
        transparent 1px
      ),
      linear-gradient(90deg, rgba(0, 255, 65, 0.015) 1px, transparent 1px);
    background-size: 30px 30px;
    pointer-events: none;
  }

  .features-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(340px, 1fr));
    gap: 1.5rem;
    position: relative;
  }

  .feature-card {
    animation: fadeUp 0.6s ease forwards;
    animation-delay: var(--delay);
    opacity: 0;
  }

  @keyframes fadeUp {
    from {
      opacity: 0;
      transform: translateY(20px);
    }
    to {
      opacity: 1;
      transform: translateY(0);
    }
  }

  .feature-content {
    padding: 1.5rem;
  }

  .feature-icon {
    display: inline-block;
    padding: 0.5rem 1rem;
    background: var(--bg-tertiary);
    border: var(--border-dim);
    margin-bottom: 1rem;
    font-size: 0.9rem;
    color: var(--accent-amber);
    font-weight: 600;
    letter-spacing: 0.05em;
  }

  .feature-card h3 {
    margin-bottom: 0.75rem;
    color: var(--text-primary);
    font-size: 1.1rem;
    text-shadow: 0 0 10px rgba(0, 255, 65, 0.3);
  }

  .feature-card p {
    font-size: 0.9rem;
    line-height: 1.7;
    margin-bottom: 1rem;
  }

  .feature-status {
    display: flex;
    align-items: center;
    gap: 0.5rem;
    font-size: 0.75rem;
    color: var(--accent-green);
    text-transform: uppercase;
    letter-spacing: 0.1em;
  }

  .feature-card:hover {
    box-shadow:
      0 0 30px rgba(0, 255, 65, 0.2),
      0 0 60px rgba(0, 255, 65, 0.1);
  }

  .feature-card:hover h3 {
    text-shadow: var(--glow-text);
  }

  @media (max-width: 768px) {
    .features-grid {
      grid-template-columns: 1fr;
    }
  }
</style>
