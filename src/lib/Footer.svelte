<script>
    const currentYear = new Date().getFullYear();

    const links = [
        { label: "FEATURES", href: "#features" },
        { label: "COMMANDS", href: "#commands" },
        { label: "QUICK_START", href: "#quick-start" },
    ];
</script>

<footer class="footer">
    <div class="container">
        <div class="footer-content">
            <div class="footer-brand">
                <div class="logo">
                    <span class="logo-ascii">[🔑]</span>
                    <span class="logo-text">
                        VAL<span class="gradient-text">KEYPER</span>
                    </span>
                </div>
                <p class="brand-desc">
                    // In-memory key-value store built in Go.<br />
                    // Fast. Reliable. Redis-compatible.
                </p>
                <div class="system-status">
                    <span class="status-dot"></span>
                    <span>SYSTEM ONLINE</span>
                </div>
            </div>

            <div class="footer-links">
                <h4>&gt; NAVIGATION</h4>
                <nav>
                    {#each links as link}
                        <a href={link.href}>
                            <span class="link-prefix">./</span>{link.label}
                        </a>
                    {/each}
                </nav>
            </div>

            <div class="footer-github">
                <h4>&gt; SOURCE_CODE</h4>
                <a
                    href="https://github.com/koul1sh/valkeyper"
                    target="_blank"
                    rel="noopener"
                    class="github-link"
                >
                    <svg
                        width="20"
                        height="20"
                        viewBox="0 0 24 24"
                        fill="currentColor"
                    >
                        <path
                            d="M12 0C5.374 0 0 5.373 0 12c0 5.302 3.438 9.8 8.207 11.387.599.111.793-.261.793-.577v-2.234c-3.338.726-4.033-1.416-4.033-1.416-.546-1.387-1.333-1.756-1.333-1.756-1.089-.745.083-.729.083-.729 1.205.084 1.839 1.237 1.839 1.237 1.07 1.834 2.807 1.304 3.492.997.107-.775.418-1.305.762-1.604-2.665-.305-5.467-1.334-5.467-5.931 0-1.311.469-2.381 1.236-3.221-.124-.303-.535-1.524.117-3.176 0 0 1.008-.322 3.301 1.23A11.509 11.509 0 0112 5.803c1.02.005 2.047.138 3.006.404 2.291-1.552 3.297-1.23 3.297-1.23.653 1.653.242 2.874.118 3.176.77.84 1.235 1.911 1.235 3.221 0 4.609-2.807 5.624-5.479 5.921.43.372.823 1.102.823 2.222v3.293c0 .319.192.694.801.576C20.566 21.797 24 17.3 24 12c0-6.627-5.373-12-12-12z"
                        />
                    </svg>
                    <span>[VIEW_REPO]</span>
                </a>
                <p class="stars-cta">
                    <span class="star-icon">★</span> Star the repository
                </p>
            </div>
        </div>

        <div class="footer-bottom">
            <p class="copyright">
                <span class="prompt">&gt;</span> © {currentYear} ValKeyper | MIT
                License
            </p>
            <p class="built-with">
                <span class="comment">//</span> Built with Go
            </p>
        </div>

        <div class="ascii-art">
            <pre>
╔═══════════════════════════════════════════╗
║  VAL::KEYPER v1.0 | IN-MEMORY DATASTORE  ║
╚═══════════════════════════════════════════╝
            </pre>
        </div>
    </div>
</footer>

<style>
    .footer {
        padding: 4rem 2rem 2rem;
        background: var(--bg-primary);
        border-top: var(--border-terminal);
        position: relative;
    }

    .footer-content {
        display: grid;
        grid-template-columns: 2fr 1fr 1.5fr;
        gap: 3rem;
        margin-bottom: 3rem;
    }

    .footer-brand {
        max-width: 320px;
    }

    .logo {
        display: flex;
        align-items: center;
        gap: 0.75rem;
        margin-bottom: 1rem;
    }

    .logo-ascii {
        font-size: 1.25rem;
        color: var(--accent-amber);
    }

    .logo-text {
        font-size: 1.25rem;
        font-weight: 700;
        letter-spacing: 0.1em;
        font-family: "Space Mono", monospace;
    }

    .brand-desc {
        font-size: 0.85rem;
        line-height: 1.8;
        margin-bottom: 1rem;
    }

    .system-status {
        display: inline-flex;
        align-items: center;
        gap: 0.5rem;
        padding: 0.5rem 1rem;
        background: var(--bg-secondary);
        border: var(--border-terminal);
        font-size: 0.75rem;
        color: var(--accent-green);
        text-transform: uppercase;
        letter-spacing: 0.1em;
    }

    .footer-links h4,
    .footer-github h4 {
        font-size: 0.8rem;
        font-weight: 600;
        color: var(--accent-amber);
        margin-bottom: 1.25rem;
        letter-spacing: 0.1em;
    }

    .footer-links nav {
        display: flex;
        flex-direction: column;
        gap: 0.75rem;
    }

    .footer-links a {
        color: var(--text-secondary);
        font-size: 0.9rem;
        transition: all var(--transition-fast);
        font-family: "IBM Plex Mono", monospace;
    }

    .footer-links a:hover {
        color: var(--accent-green);
        text-shadow: var(--glow-text);
    }

    .link-prefix {
        color: var(--text-muted);
    }

    .github-link {
        display: inline-flex;
        align-items: center;
        gap: 0.75rem;
        padding: 0.875rem 1.25rem;
        background: transparent;
        border: var(--border-terminal);
        color: var(--accent-green);
        font-weight: 600;
        font-size: 0.85rem;
        letter-spacing: 0.05em;
        transition: all var(--transition-normal);
    }

    .github-link:hover {
        background: var(--accent-green);
        color: var(--bg-primary);
        box-shadow: var(--glow-green);
    }

    .github-link:hover svg {
        fill: var(--bg-primary);
    }

    .stars-cta {
        margin-top: 1rem;
        font-size: 0.85rem;
        color: var(--text-muted);
    }

    .star-icon {
        color: var(--accent-amber);
    }

    .footer-bottom {
        display: flex;
        justify-content: space-between;
        align-items: center;
        padding-top: 2rem;
        border-top: var(--border-dim);
    }

    .footer-bottom p {
        font-size: 0.85rem;
        color: var(--text-muted);
    }

    .prompt {
        color: var(--accent-green);
    }

    .comment {
        color: var(--text-dim);
    }

    .ascii-art {
        margin-top: 2rem;
        text-align: center;
    }

    .ascii-art pre {
        display: inline-block;
        font-size: 0.7rem;
        color: var(--text-dim);
        line-height: 1.4;
    }

    @media (max-width: 768px) {
        .footer-content {
            grid-template-columns: 1fr;
            gap: 2rem;
        }

        .footer-brand {
            max-width: none;
        }

        .footer-bottom {
            flex-direction: column;
            gap: 0.5rem;
            text-align: center;
        }

        .ascii-art pre {
            font-size: 0.55rem;
        }
    }
</style>
