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
            <h2>COMMAND.<span class="gradient-text">REFERENCE</span></h2>
            <p>
                // Redis-compatible command set. Full protocol support enabled.
            </p>
        </div>

        <div class="commands-wrapper">
            <div class="commands-table terminal-window">
                <div class="terminal-header">
                    <div class="terminal-buttons">
                        <span></span><span></span><span></span>
                    </div>
                    <span class="terminal-title">command_list.db</span>
                </div>
                <div class="table-content">
                    <div class="table-header">
                        <span>COMMAND</span>
                        <span>DESCRIPTION</span>
                        <span class="hide-mobile">EXAMPLE</span>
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
                            {#if activeCommand === i}
                                <span class="row-cursor"></span>
                            {/if}
                        </div>
                    {/each}
                </div>
            </div>

            <div class="commands-preview terminal-window">
                <div class="terminal-header">
                    <div class="terminal-buttons">
                        <span></span><span></span><span></span>
                    </div>
                    <span class="terminal-title">live_preview.sh</span>
                    <span class="preview-status">
                        <span class="status-dot"></span>
                        LIVE
                    </span>
                </div>
                <div class="code-block">
                    <pre>{#if activeCommand !== null}<span class="command"
                                >127.0.0.1:6379&gt;</span
                            > <span class="keyword"
                                >{commands[activeCommand].example}</span
                            >
<span class="string">OK</span><span class="cursor"
                            ></span>{:else}<span class="comment"
                                ># Hover over a command to see an example</span
                            >

<span class="command">127.0.0.1:6379&gt;</span
                            > <span class="keyword">PING</span>
<span
                                class="string">PONG</span
                            ><span class="cursor"></span>{/if}</pre>
                </div>
            </div>
        </div>
    </div>
</section>

<style>
    .commands {
        padding: var(--section-padding);
        background: var(--bg-primary);
        position: relative;
    }

    .commands-wrapper {
        display: grid;
        grid-template-columns: 1fr 380px;
        gap: 2rem;
        align-items: start;
    }

    .table-content {
        overflow: hidden;
    }

    .table-header,
    .table-row {
        display: grid;
        grid-template-columns: 200px 1fr 180px;
        gap: 1rem;
        padding: 1rem 1.5rem;
        align-items: center;
        position: relative;
    }

    .table-header {
        background: var(--bg-tertiary);
        font-weight: 600;
        font-size: 0.75rem;
        text-transform: uppercase;
        letter-spacing: 0.1em;
        color: var(--text-muted);
        border-bottom: var(--border-dim);
    }

    .table-row {
        border-top: var(--border-dim);
        transition: all var(--transition-fast);
        cursor: pointer;
    }

    .table-row:hover,
    .table-row.active {
        background: rgba(0, 255, 65, 0.05);
    }

    .table-row.active {
        border-left: 2px solid var(--accent-green);
        box-shadow: inset 0 0 30px rgba(0, 255, 65, 0.05);
    }

    .row-cursor {
        position: absolute;
        left: 0.75rem;
        width: 6px;
        height: 1em;
        background: var(--accent-green);
        animation: blink 1s step-end infinite;
        box-shadow: 0 0 10px rgba(0, 255, 65, 0.8);
    }

    @keyframes blink {
        0%,
        100% {
            opacity: 1;
        }
        50% {
            opacity: 0;
        }
    }

    .command-name {
        color: var(--accent-green);
        font-size: 0.85rem;
        font-weight: 500;
    }

    .command-desc {
        color: var(--text-secondary);
        font-size: 0.9rem;
    }

    .command-example {
        color: var(--text-muted);
        font-size: 0.8rem;
    }

    .commands-preview {
        position: sticky;
        top: 2rem;
    }

    .preview-status {
        margin-left: auto;
        display: flex;
        align-items: center;
        gap: 0.5rem;
        font-size: 0.7rem;
        color: var(--accent-green);
        text-transform: uppercase;
        letter-spacing: 0.1em;
    }

    .commands-preview .code-block {
        border: none;
        border-radius: 0;
        min-height: 140px;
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
