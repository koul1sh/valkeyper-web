<script>
    const currentYear = new Date().getFullYear();

    const links = [
        { label: "Features", href: "#features" },
        { label: "Commands", href: "#commands" },
        { label: "Quick Start", href: "#quick-start" },
    ];
</script>

<footer class="footer">
    <div class="container">
        <div class="footer-content">
            <div class="footer-brand">
                <div class="logo">
                    <span class="logo-icon">🔑</span>
                    <span class="logo-text"
                        >Val<span class="gradient-text">Keyper</span></span
                    >
                </div>
                <p>
                    An in-memory key-value store built in Go. Fast, reliable,
                    and Redis-compatible.
                </p>
            </div>

            <div class="footer-links">
                <h4>Quick Links</h4>
                <nav>
                    {#each links as link}
                        <a href={link.href}>{link.label}</a>
                    {/each}
                </nav>
            </div>

            <div class="footer-github">
                <h4>Open Source</h4>
                <a
                    href="https://github.com/koul1sh/valkeyper"
                    target="_blank"
                    rel="noopener"
                    class="github-link"
                >
                    <svg
                        width="24"
                        height="24"
                        viewBox="0 0 24 24"
                        fill="currentColor"
                    >
                        <path
                            d="M12 0C5.374 0 0 5.373 0 12c0 5.302 3.438 9.8 8.207 11.387.599.111.793-.261.793-.577v-2.234c-3.338.726-4.033-1.416-4.033-1.416-.546-1.387-1.333-1.756-1.333-1.756-1.089-.745.083-.729.083-.729 1.205.084 1.839 1.237 1.839 1.237 1.07 1.834 2.807 1.304 3.492.997.107-.775.418-1.305.762-1.604-2.665-.305-5.467-1.334-5.467-5.931 0-1.311.469-2.381 1.236-3.221-.124-.303-.535-1.524.117-3.176 0 0 1.008-.322 3.301 1.23A11.509 11.509 0 0112 5.803c1.02.005 2.047.138 3.006.404 2.291-1.552 3.297-1.23 3.297-1.23.653 1.653.242 2.874.118 3.176.77.84 1.235 1.911 1.235 3.221 0 4.609-2.807 5.624-5.479 5.921.43.372.823 1.102.823 2.222v3.293c0 .319.192.694.801.576C20.566 21.797 24 17.3 24 12c0-6.627-5.373-12-12-12z"
                        />
                    </svg>
                    <span>View on GitHub</span>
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
                <p class="stars-cta">⭐ Star us on GitHub</p>
            </div>
        </div>

        <div class="footer-bottom">
            <p>
                &copy; {currentYear} ValKeyper. Open source under MIT License.
            </p>
            <p class="built-with">Built with 💜 in Go</p>
        </div>
    </div>
</footer>

<style>
    .footer {
        padding: 4rem 2rem 2rem;
        background: var(--bg-secondary);
        border-top: 1px solid var(--glass-border);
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

    .logo-icon {
        font-size: 1.75rem;
    }

    .logo-text {
        font-size: 1.5rem;
        font-weight: 700;
        letter-spacing: -0.02em;
    }

    .footer-brand p {
        font-size: 0.95rem;
        line-height: 1.7;
    }

    .footer-links h4,
    .footer-github h4 {
        font-size: 0.9rem;
        font-weight: 600;
        text-transform: uppercase;
        letter-spacing: 0.05em;
        color: var(--text-muted);
        margin-bottom: 1.25rem;
    }

    .footer-links nav {
        display: flex;
        flex-direction: column;
        gap: 0.75rem;
    }

    .footer-links a {
        color: var(--text-secondary);
        text-decoration: none;
        font-size: 0.95rem;
        transition: color var(--transition-fast);
    }

    .footer-links a:hover {
        color: var(--accent-cyan);
    }

    .github-link {
        display: inline-flex;
        align-items: center;
        gap: 0.75rem;
        padding: 0.875rem 1.25rem;
        background: var(--glass-bg);
        border: 1px solid var(--glass-border);
        border-radius: var(--radius-md);
        color: var(--text-primary);
        text-decoration: none;
        font-weight: 500;
        transition: all var(--transition-normal);
    }

    .github-link:hover {
        background: rgba(255, 255, 255, 0.08);
        border-color: var(--accent-cyan);
        transform: translateY(-2px);
    }

    .stars-cta {
        margin-top: 1rem;
        font-size: 0.9rem;
        color: var(--text-muted);
    }

    .footer-bottom {
        display: flex;
        justify-content: space-between;
        align-items: center;
        padding-top: 2rem;
        border-top: 1px solid var(--glass-border);
    }

    .footer-bottom p {
        font-size: 0.9rem;
        color: var(--text-muted);
    }

    .built-with {
        display: flex;
        align-items: center;
        gap: 0.25rem;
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
    }
</style>
