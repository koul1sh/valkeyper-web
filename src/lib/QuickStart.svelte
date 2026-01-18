<script>
    let activeTab = "install";

    const tabs = [
        { id: "install", label: "[INSTALL]", led: true },
        { id: "replication", label: "[REPLICATE]", led: true },
        { id: "transactions", label: "[TRANSACT]", led: true },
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
            <h2>INIT.<span class="gradient-text">SEQUENCE</span></h2>
            <p>
                // Execute installation protocol. No complex configuration
                required.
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
                        {#if activeTab === tab.id}
                            <span class="tab-led"></span>
                        {/if}
                        {tab.label}
                    </button>
                {/each}
            </div>

            <div class="tab-content terminal-window">
                <div class="terminal-header">
                    <div class="terminal-buttons">
                        <span></span><span></span><span></span>
                    </div>
                    <span class="terminal-title">
                        {activeTab === "install"
                            ? "setup.sh"
                            : activeTab === "replication"
                              ? "replica.conf"
                              : "transaction.log"}
                    </span>
                    {#if activeTab === "install"}
                        <button
                            class="copy-btn"
                            on:click={() =>
                                copyToClipboard(
                                    "git clone https://github.com/koul1sh/valkeyper.git && cd valkeyper && go build && ./valkeyper",
                                )}
                        >
                            {copied ? "[ ✓ COPIED ]" : "[ COPY ]"}
                        </button>
                    {/if}
                </div>

                <div class="tab-body">
                    {#if activeTab === "install"}
                        <div class="code-section">
                            <div class="code-label">&gt; CLONE_AND_BUILD</div>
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
<span class="string">[OK] ValKeyper started on port 6379...</span><span
                                        class="cursor"></span></pre>
                            </div>
                        </div>

                        <div class="code-section">
                            <div class="code-label">&gt; CONNECT_CLIENT</div>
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
                            <div class="code-label">
                                &gt; MASTER_SLAVE_SETUP
                            </div>
                            <div class="code-block">
                                <pre><span class="comment"
                                        ># Terminal 1: Start master server</span
                                    >
<span class="command">$</span> ./valkeyper --port 6379

<span class="comment"># Terminal 2: Start slave server</span>
<span class="command">$</span
                                    > ./valkeyper --port 6380 --replicaof "127.0.0.1 6379"
<span class="string">[SYNC] Replicating from 127.0.0.1:6379...</span></pre>
                            </div>
                        </div>

                        <div class="replication-diagram">
                            <div class="node master">
                                <div class="node-icon">[M]</div>
                                <div class="node-label">MASTER</div>
                                <div class="node-port">:6379</div>
                                <span class="status-dot"></span>
                            </div>
                            <div class="sync-arrow">
                                <span>───SYNC───&gt;</span>
                            </div>
                            <div class="node slave">
                                <div class="node-icon">[S]</div>
                                <div class="node-label">SLAVE</div>
                                <div class="node-port">:6380</div>
                                <span class="status-dot"></span>
                            </div>
                        </div>
                    {:else if activeTab === "transactions"}
                        <div class="code-section">
                            <div class="code-label">&gt; ATOMIC_OPERATIONS</div>
                            <div class="code-block">
                                <pre><span class="command"
                                        >127.0.0.1:6379&gt;</span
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
                            <span class="info-icon">[!]</span>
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
    </div>
</section>

<style>
    .quick-start {
        padding: var(--section-padding);
        background: var(--bg-secondary);
    }

    .quick-start-content {
        max-width: 850px;
        margin: 0 auto;
    }

    .tabs {
        display: flex;
        gap: 0;
        margin-bottom: -1px;
        position: relative;
        z-index: 1;
    }

    .tab {
        display: flex;
        align-items: center;
        gap: 0.5rem;
        padding: 1rem 1.5rem;
        background: var(--bg-tertiary);
        border: var(--border-dim);
        border-bottom: none;
        color: var(--text-muted);
        font-size: 0.85rem;
        font-weight: 600;
        font-family: "IBM Plex Mono", monospace;
        letter-spacing: 0.05em;
        cursor: pointer;
        transition: all var(--transition-fast);
    }

    .tab:hover {
        color: var(--text-secondary);
    }

    .tab.active {
        background: var(--bg-secondary);
        border-color: var(--accent-green);
        border-bottom-color: var(--bg-secondary);
        color: var(--accent-green);
        box-shadow: 0 -5px 20px rgba(0, 255, 65, 0.1);
    }

    .tab-led {
        width: 6px;
        height: 6px;
        background: var(--accent-green);
        border-radius: 50%;
        box-shadow: 0 0 8px rgba(0, 255, 65, 0.8);
        animation: pulse-led 2s ease-in-out infinite;
    }

    @keyframes pulse-led {
        0%,
        100% {
            opacity: 1;
        }
        50% {
            opacity: 0.5;
        }
    }

    .tab-content {
        border-radius: 0;
    }

    .tab-content .terminal-header {
        border-top: var(--border-terminal);
    }

    .tab-body {
        padding: 1.5rem;
    }

    .code-section {
        margin-bottom: 1.5rem;
    }

    .code-section:last-child {
        margin-bottom: 0;
    }

    .code-label {
        font-size: 0.75rem;
        font-weight: 600;
        color: var(--accent-amber);
        text-transform: uppercase;
        letter-spacing: 0.1em;
        margin-bottom: 0.5rem;
    }

    .copy-btn {
        margin-left: auto;
        padding: 0.35rem 0.75rem;
        background: transparent;
        border: var(--border-dim);
        color: var(--text-muted);
        font-size: 0.7rem;
        font-family: "IBM Plex Mono", monospace;
        letter-spacing: 0.05em;
        cursor: pointer;
        transition: all var(--transition-fast);
    }

    .copy-btn:hover {
        color: var(--accent-green);
        border-color: var(--accent-green);
    }

    .replication-diagram {
        display: flex;
        align-items: center;
        justify-content: center;
        gap: 1.5rem;
        margin-top: 2rem;
        padding: 2rem;
        background: var(--bg-tertiary);
        border: var(--border-dim);
    }

    .node {
        padding: 1.5rem 2rem;
        background: var(--bg-secondary);
        border: var(--border-terminal);
        text-align: center;
        position: relative;
    }

    .node .status-dot {
        position: absolute;
        top: 0.75rem;
        right: 0.75rem;
    }

    .node.master {
        box-shadow: 0 0 20px rgba(0, 255, 65, 0.2);
    }

    .node.slave {
        box-shadow: 0 0 20px rgba(255, 165, 0, 0.2);
        border-color: var(--accent-amber);
    }

    .node.slave .status-dot {
        background: var(--accent-amber);
    }

    .node-icon {
        font-size: 1.25rem;
        font-weight: 700;
        color: var(--accent-green);
        margin-bottom: 0.5rem;
    }

    .node.slave .node-icon {
        color: var(--accent-amber);
    }

    .node-label {
        font-weight: 600;
        font-size: 0.85rem;
        letter-spacing: 0.1em;
        margin-bottom: 0.25rem;
    }

    .node-port {
        color: var(--text-muted);
        font-size: 0.85rem;
    }

    .sync-arrow {
        color: var(--text-muted);
        font-size: 0.85rem;
        animation: arrow-pulse 2s ease-in-out infinite;
    }

    @keyframes arrow-pulse {
        0%,
        100% {
            opacity: 0.5;
            color: var(--text-muted);
        }
        50% {
            opacity: 1;
            color: var(--accent-green);
        }
    }

    .transaction-info {
        display: flex;
        gap: 1rem;
        align-items: flex-start;
        margin-top: 1.5rem;
        padding: 1rem 1.25rem;
        background: rgba(255, 165, 0, 0.1);
        border: 1px solid rgba(255, 165, 0, 0.3);
    }

    .info-icon {
        color: var(--accent-amber);
        font-weight: 700;
    }

    .transaction-info p {
        font-size: 0.9rem;
        margin: 0;
        color: var(--text-secondary);
    }

    @media (max-width: 768px) {
        .tabs {
            flex-wrap: wrap;
        }

        .tab {
            padding: 0.75rem 1rem;
            font-size: 0.75rem;
            flex: 1;
            justify-content: center;
        }

        .tab-body {
            padding: 1rem;
        }

        .replication-diagram {
            flex-direction: column;
            gap: 1rem;
        }

        .sync-arrow {
            transform: rotate(90deg);
        }
    }
</style>
