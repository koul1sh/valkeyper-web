<script>
    let activeTab = "install";

    const tabs = [
        { id: "install", label: "Installation" },
        { id: "replication", label: "Replication" },
        { id: "transactions", label: "Transactions" },
    ];

    let copied = false;

    function copyToClipboard(text) {
        navigator.clipboard.writeText(text);
        copied = true;
        setTimeout(() => (copied = false), 2000);
    }
</script>

<section class="quick-start" id="quick-start">
    <div class="container">
        <div class="section-title">
            <h2>Get Started in <span class="gradient-text">Seconds</span></h2>
            <p>
                Up and running with just a few commands. No complex
                configuration needed.
            </p>
        </div>

        <div class="quick-start-content">
            <div class="tabs">
                {#each tabs as tab}
                    <button
                        class="tab"
                        class:active={activeTab === tab.id}
                        on:click={() => (activeTab = tab.id)}
                    >
                        {tab.label}
                    </button>
                {/each}
            </div>

            <div class="tab-content glass-card">
                {#if activeTab === "install"}
                    <div class="code-section">
                        <div class="code-header-mini">
                            <span>Clone & Build</span>
                            <button
                                class="copy-btn"
                                on:click={() =>
                                    copyToClipboard(
                                        "git clone https://github.com/koul1sh/valkeyper.git && cd valkeyper && go build && ./valkeyper",
                                    )}
                            >
                                {copied ? "✓ Copied" : "Copy"}
                            </button>
                        </div>
                        <div class="code-block">
                            <pre><span class="comment"
                                    ># Clone the repository</span
                                >
<span class="command">$</span
                                > git clone https://github.com/koul1sh/valkeyper.git
<span class="command">$</span> cd valkeyper

<span class="comment"># Build the project</span>
<span class="command">$</span> go build

<span class="comment"># Run the server</span>
<span class="command">$</span> ./valkeyper
<span class="string">ValKeyper started on port 6379...</span></pre>
                        </div>
                    </div>

                    <div class="code-section">
                        <div class="code-header-mini">
                            <span>Connect with redis-cli</span>
                        </div>
                        <div class="code-block">
                            <pre><span class="command">$</span
                                > redis-cli -p 6379

<span class="command">127.0.0.1:6379&gt;</span> <span class="keyword">PING</span
                                >
<span class="string">PONG</span>

<span class="command">127.0.0.1:6379&gt;</span> <span class="keyword">SET</span
                                > greeting "Hello, World!"
<span class="string">OK</span>

<span class="command">127.0.0.1:6379&gt;</span> <span class="keyword">GET</span
                                > greeting
<span class="string">"Hello, World!"</span></pre>
                        </div>
                    </div>
                {:else if activeTab === "replication"}
                    <div class="code-section">
                        <div class="code-header-mini">
                            <span>Master-Slave Setup</span>
                        </div>
                        <div class="code-block">
                            <pre><span class="comment"
                                    ># Terminal 1: Start master server</span
                                >
<span class="command">$</span> ./valkeyper --port 6379

<span class="comment"># Terminal 2: Start slave server</span>
<span class="command">$</span
                                > ./valkeyper --port 6380 --replicaof "127.0.0.1 6379"
<span class="string">Replicating from 127.0.0.1:6379...</span></pre>
                        </div>
                    </div>

                    <div class="replication-diagram">
                        <div class="node master">
                            <div class="node-label">Master</div>
                            <div class="node-port">:6379</div>
                        </div>
                        <div class="arrow">→</div>
                        <div class="node slave">
                            <div class="node-label">Slave</div>
                            <div class="node-port">:6380</div>
                        </div>
                    </div>
                {:else if activeTab === "transactions"}
                    <div class="code-section">
                        <div class="code-header-mini">
                            <span>Atomic Operations</span>
                        </div>
                        <div class="code-block">
                            <pre><span class="command">127.0.0.1:6379&gt;</span
                                > <span class="keyword">MULTI</span>
<span class="string">OK</span>

<span class="command">127.0.0.1:6379&gt;</span> <span class="keyword">SET</span
                                > balance 100
<span class="string">QUEUED</span>

<span class="command">127.0.0.1:6379&gt;</span> <span class="keyword">INCR</span
                                > balance
<span class="string">QUEUED</span>

<span class="command">127.0.0.1:6379&gt;</span> <span class="keyword">EXEC</span
                                >
<span class="string">1) OK</span>
<span class="string">2) (integer) 101</span></pre>
                        </div>
                    </div>

                    <div class="transaction-info">
                        <div class="info-icon">💡</div>
                        <p>
                            All commands between MULTI and EXEC are executed
                            atomically, ensuring data consistency even under
                            high concurrency.
                        </p>
                    </div>
                {/if}
            </div>
        </div>
    </div>
</section>

<style>
    .quick-start {
        padding: var(--section-padding);
    }

    .quick-start-content {
        max-width: 800px;
        margin: 0 auto;
    }

    .tabs {
        display: flex;
        gap: 0.5rem;
        margin-bottom: -1px;
        position: relative;
        z-index: 1;
    }

    .tab {
        padding: 1rem 1.5rem;
        background: transparent;
        border: 1px solid transparent;
        border-bottom: none;
        border-radius: var(--radius-md) var(--radius-md) 0 0;
        color: var(--text-muted);
        font-size: 0.95rem;
        font-weight: 500;
        cursor: pointer;
        transition: all var(--transition-fast);
    }

    .tab:hover {
        color: var(--text-secondary);
    }

    .tab.active {
        background: var(--glass-bg);
        border-color: var(--glass-border);
        color: var(--text-primary);
    }

    .tab-content {
        border-radius: 0 var(--radius-lg) var(--radius-lg) var(--radius-lg);
        padding: 2rem;
    }

    .code-section {
        margin-bottom: 1.5rem;
    }

    .code-section:last-child {
        margin-bottom: 0;
    }

    .code-header-mini {
        display: flex;
        justify-content: space-between;
        align-items: center;
        margin-bottom: 0.75rem;
        font-size: 0.875rem;
        font-weight: 500;
        color: var(--text-secondary);
    }

    .copy-btn {
        padding: 0.35rem 0.75rem;
        background: var(--bg-tertiary);
        border: 1px solid var(--glass-border);
        border-radius: var(--radius-sm);
        color: var(--text-muted);
        font-size: 0.8rem;
        cursor: pointer;
        transition: all var(--transition-fast);
    }

    .copy-btn:hover {
        color: var(--text-primary);
        border-color: var(--accent-cyan);
    }

    .replication-diagram {
        display: flex;
        align-items: center;
        justify-content: center;
        gap: 2rem;
        margin-top: 2rem;
        padding: 2rem;
        background: var(--bg-tertiary);
        border-radius: var(--radius-md);
    }

    .node {
        padding: 1.5rem 2rem;
        border-radius: var(--radius-md);
        text-align: center;
    }

    .node.master {
        background: linear-gradient(
            135deg,
            rgba(34, 211, 238, 0.2),
            rgba(34, 211, 238, 0.05)
        );
        border: 1px solid rgba(34, 211, 238, 0.3);
    }

    .node.slave {
        background: linear-gradient(
            135deg,
            rgba(168, 85, 247, 0.2),
            rgba(168, 85, 247, 0.05)
        );
        border: 1px solid rgba(168, 85, 247, 0.3);
    }

    .node-label {
        font-weight: 600;
        margin-bottom: 0.25rem;
    }

    .node-port {
        color: var(--text-muted);
        font-family: "JetBrains Mono", monospace;
        font-size: 0.9rem;
    }

    .arrow {
        font-size: 2rem;
        color: var(--text-muted);
        animation: arrowPulse 1.5s ease-in-out infinite;
    }

    @keyframes arrowPulse {
        0%,
        100% {
            opacity: 0.5;
            transform: translateX(0);
        }
        50% {
            opacity: 1;
            transform: translateX(5px);
        }
    }

    .transaction-info {
        display: flex;
        gap: 1rem;
        align-items: flex-start;
        margin-top: 1.5rem;
        padding: 1rem 1.25rem;
        background: rgba(34, 211, 238, 0.1);
        border: 1px solid rgba(34, 211, 238, 0.2);
        border-radius: var(--radius-md);
    }

    .info-icon {
        font-size: 1.25rem;
    }

    .transaction-info p {
        font-size: 0.95rem;
        margin: 0;
        color: var(--text-secondary);
    }

    @media (max-width: 768px) {
        .tabs {
            flex-wrap: wrap;
        }

        .tab {
            padding: 0.75rem 1rem;
            font-size: 0.875rem;
        }

        .tab-content {
            padding: 1.5rem;
        }

        .replication-diagram {
            flex-direction: column;
            gap: 1rem;
        }

        .arrow {
            transform: rotate(90deg);
        }
    }
</style>
