<script>
  const features = [
    {
      icon: '💾',
      title: 'Persistence',
      description: 'Durable data storage with RDB file support. Your data survives restarts and crashes.',
      color: 'cyan'
    },
    {
      icon: '🔄',
      title: 'Replication',
      description: 'Built-in master-slave replication for high availability and failover protection.',
      color: 'purple'
    },
    {
      icon: '📊',
      title: 'Streams',
      description: 'Event-driven data flows with XADD support. Perfect for real-time applications.',
      color: 'pink'
    },
    {
      icon: '⚡',
      title: 'Transactions',
      description: 'Atomic operations with MULTI/EXEC. Ensure data consistency across commands.',
      color: 'blue'
    },
    {
      icon: '⏱️',
      title: 'TTL Support',
      description: 'Set expiration times on keys with EXPIRE. Automatic cache invalidation built-in.',
      color: 'cyan'
    },
    {
      icon: '🔌',
      title: 'Redis Compatible',
      description: 'Works with redis-cli out of the box. Zero learning curve for Redis users.',
      color: 'purple'
    }
  ];
</script>

<section class="features" id="features">
  <div class="container">
    <div class="section-title">
      <h2>Built for <span class="gradient-text">Performance</span></h2>
      <p>Everything you need from an in-memory datastore, with the simplicity of Go.</p>
    </div>
    
    <div class="features-grid">
      {#each features as feature, i}
        <div class="feature-card glass-card" style="--delay: {i * 0.1}s; --accent: var(--accent-{feature.color})">
          <div class="feature-icon">
            <span>{feature.icon}</span>
          </div>
          <h3>{feature.title}</h3>
          <p>{feature.description}</p>
          <div class="feature-glow"></div>
        </div>
      {/each}
    </div>
  </div>
</section>

<style>
  .features {
    padding: var(--section-padding);
    position: relative;
  }
  
  .features-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(320px, 1fr));
    gap: 1.5rem;
  }
  
  .feature-card {
    position: relative;
    padding: 2rem;
    overflow: hidden;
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
  
  .feature-icon {
    width: 60px;
    height: 60px;
    display: flex;
    align-items: center;
    justify-content: center;
    background: linear-gradient(135deg, rgba(34, 211, 238, 0.15), rgba(168, 85, 247, 0.15));
    border-radius: var(--radius-md);
    margin-bottom: 1.5rem;
    font-size: 1.75rem;
  }
  
  .feature-card h3 {
    margin-bottom: 0.75rem;
    color: var(--text-primary);
  }
  
  .feature-card p {
    font-size: 1rem;
    line-height: 1.7;
  }
  
  .feature-glow {
    position: absolute;
    bottom: -50%;
    left: 50%;
    transform: translateX(-50%);
    width: 200px;
    height: 200px;
    background: radial-gradient(circle, var(--accent) 0%, transparent 70%);
    opacity: 0;
    transition: opacity var(--transition-normal);
    pointer-events: none;
  }
  
  .feature-card:hover .feature-glow {
    opacity: 0.15;
  }
  
  @media (max-width: 768px) {
    .features-grid {
      grid-template-columns: 1fr;
    }
  }
</style>
