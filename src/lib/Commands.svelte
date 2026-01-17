<script>
    const commands = [
        {
            cmd: "SET key value",
            desc: "Set a key to a specific value",
            example: 'SET user:1 "John"',
        },
        {
            cmd: "GET key",
            desc: "Get the value of a key",
            example: "GET user:1",
        },
        {
            cmd: "EXPIRE key seconds",
            desc: "Set a timeout on a key",
            example: "EXPIRE session 3600",
        },
        { cmd: "DEL key", desc: "Delete a key", example: "DEL temp:cache" },
        {
            cmd: "INCR key",
            desc: "Increment integer value by one",
            example: "INCR page:views",
        },
        {
            cmd: "XADD stream key value",
            desc: "Add an entry to a stream",
            example: 'XADD logs * msg "error"',
        },
        { cmd: "MULTI", desc: "Start a transaction", example: "MULTI" },
        { cmd: "EXEC", desc: "Execute a transaction", example: "EXEC" },
    ];

    let activeCommand = null;
</script>

<section class="commands" id="commands">
    <div class="container">
        <div class="section-title">
            <h2>Supported <span class="gradient-text">Commands</span></h2>
            <p>
                All the essential Redis commands you need, fully compatible with
                redis-cli.
            </p>
        </div>

        <div class="commands-wrapper">
            <div class="commands-table glass-card">
                <div class="table-header">
                    <span>Command</span>
                    <span>Description</span>
                    <span class="hide-mobile">Example</span>
                </div>

                {#each commands as command, i}
                    <div
                        class="table-row"
                        class:active={activeCommand === i}
                        on:mouseenter={() => (activeCommand = i)}
                        on:mouseleave={() => (activeCommand = null)}
                        role="button"
                        tabindex="0"
                    >
                        <code class="command-name">{command.cmd}</code>
                        <span class="command-desc">{command.desc}</span>
                        <code class="command-example hide-mobile"
                            >{command.example}</code
                        >
                    </div>
                {/each}
            </div>

            <div class="commands-preview glass-card">
                <div class="preview-header">
                    <span class="preview-dot"></span>
                    <span>Live Example</span>
                </div>
                <div class="code-block">
                    <pre>{#if activeCommand !== null}<span class="command"
                                >127.0.0.1:6379&gt;</span
                            > <span class="keyword"
                                >{commands[activeCommand].example}</span
                            >
<span class="string">OK</span>{:else}<span
                                class="comment"
                                ># Hover over a command to see an example</span
                            >

<span class="command">127.0.0.1:6379&gt;</span
                            > <span class="keyword">PING</span>
<span
                                class="string">PONG</span
                            >{/if}</pre>
                </div>
            </div>
        </div>
    </div>
</section>

<style>
    .commands {
        padding: var(--section-padding);
        background: linear-gradient(
            180deg,
            transparent,
            var(--bg-secondary) 50%,
            transparent
        );
    }

    .commands-wrapper {
        display: grid;
        grid-template-columns: 1fr 350px;
        gap: 2rem;
        align-items: start;
    }

    .commands-table {
        overflow: hidden;
    }

    .table-header,
    .table-row {
        display: grid;
        grid-template-columns: 200px 1fr 180px;
        gap: 1rem;
        padding: 1rem 1.5rem;
        align-items: center;
    }

    .table-header {
        background: var(--bg-tertiary);
        font-weight: 600;
        font-size: 0.875rem;
        text-transform: uppercase;
        letter-spacing: 0.05em;
        color: var(--text-muted);
    }

    .table-row {
        border-top: 1px solid var(--glass-border);
        transition: all var(--transition-fast);
        cursor: pointer;
    }

    .table-row:hover,
    .table-row.active {
        background: rgba(34, 211, 238, 0.05);
    }

    .command-name {
        color: var(--accent-cyan);
        font-size: 0.9rem;
        font-weight: 500;
    }

    .command-desc {
        color: var(--text-secondary);
        font-size: 0.95rem;
    }

    .command-example {
        color: var(--text-muted);
        font-size: 0.85rem;
    }

    .commands-preview {
        position: sticky;
        top: 2rem;
    }

    .preview-header {
        display: flex;
        align-items: center;
        gap: 0.75rem;
        padding: 1rem 1.5rem;
        background: var(--bg-tertiary);
        border-bottom: 1px solid var(--glass-border);
        font-size: 0.9rem;
        font-weight: 500;
    }

    .preview-dot {
        width: 8px;
        height: 8px;
        border-radius: 50%;
        background: var(--accent-cyan);
        animation: pulse-glow 2s ease-in-out infinite;
    }

    .commands-preview .code-block {
        border: none;
        border-radius: 0;
        min-height: 120px;
    }

    @keyframes pulse-glow {
        0%,
        100% {
            box-shadow: 0 0 0 0 rgba(34, 211, 238, 0.4);
        }
        50% {
            box-shadow: 0 0 0 8px rgba(34, 211, 238, 0);
        }
    }

    @media (max-width: 1024px) {
        .commands-wrapper {
            grid-template-columns: 1fr;
        }

        .commands-preview {
            position: static;
        }
    }

    @media (max-width: 768px) {
        .table-header,
        .table-row {
            grid-template-columns: 1fr 1.5fr;
        }

        .hide-mobile {
            display: none;
        }
    }
</style>
