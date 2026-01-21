<!doctype html>
<html lang="en" class="h-full">

<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>The Daily Scope Hub</title>
  <script src="/_sdk/element_sdk.js"></script>
  <script src="https://cdn.tailwindcss.com"></script>
  <link
    href="https://fonts.googleapis.com/css2?family=Crimson+Pro:wght@400;600;700&amp;family=Inter:wght@400;500;600&amp;display=swap"
    rel="stylesheet">
  <style>
    body {
      box-sizing: border-box;
    }

    :root {
      --background: #fdfcfb;
      --surface: #ffffff;
      --text: #1a1a1a;
      --primary: #d97706;
      --secondary: #6366f1;
    }

    * {
      box-sizing: border-box;
    }

    body {
      font-family: 'Inter', -apple-system, BlinkMacSystemFont, sans-serif;
      margin: 0;
      padding: 0;
      background: var(--background);
      color: var(--text);
    }

    .heading-font {
      font-family: 'Crimson Pro', Georgia, serif;
    }

    .category-badge {
      display: inline-block;
      padding: 0.375rem 0.875rem;
      border-radius: 2rem;
      font-size: 0.8125rem;
      font-weight: 500;
      text-transform: uppercase;
      letter-spacing: 0.05em;
      transition: all 0.3s ease;
    }

    .card {
      background: var(--surface);
      border-radius: 0.75rem;
      overflow: hidden;
      transition: all 0.4s cubic-bezier(0.4, 0, 0.2, 1);
      box-shadow: 0 1px 3px rgba(0, 0, 0, 0.05);
    }

    .card:hover {
      transform: translateY(-0.5rem);
      box-shadow: 0 20px 40px rgba(0, 0, 0, 0.12);
    }

    .featured-card {
      position: relative;
      height: 500px;
      background: linear-gradient(135deg, var(--primary), var(--secondary));
      border-radius: 1rem;
      overflow: hidden;
      cursor: pointer;
    }

    .featured-overlay {
      position: absolute;
      inset: 0;
      background: linear-gradient(to top, rgba(0, 0, 0, 0.8) 0%, rgba(0, 0, 0, 0.3) 50%, transparent 100%);
      padding: 2.5rem;
      display: flex;
      flex-direction: column;
      justify-content: flex-end;
      color: white;
    }

    .nav-link {
      color: var(--text);
      text-decoration: none;
      font-weight: 500;
      padding: 0.5rem 1rem;
      border-radius: 0.5rem;
      transition: all 0.2s ease;
      font-size: 0.9375rem;
    }

    .nav-link:hover {
      background: rgba(0, 0, 0, 0.05);
      color: var(--primary);
    }

    .read-more {
      color: var(--primary);
      font-weight: 600;
      text-decoration: none;
      display: inline-flex;
      align-items: center;
      gap: 0.5rem;
      transition: gap 0.3s ease;
      font-size: 0.9375rem;
    }

    .read-more:hover {
      gap: 0.875rem;
    }

    .post-image {
      width: 100%;
      height: 220px;
      object-fit: cover;
      background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
    }

    @media (max-width: 768px) {
      .featured-card {
        height: 400px;
      }

      .featured-overlay {
        padding: 1.5rem;
      }
    }
  </style>
  <style>
    @view-transition {
      navigation: auto;
    }
  </style>
  <script src="/_sdk/data_sdk.js" type="text/javascript"></script>
</head>

<body class="h-full">
  <div id="app-wrapper" class="w-full h-full overflow-auto"><!-- Navigation -->
    <nav
      style="background: var(--surface); border-bottom: 1px solid rgba(0,0,0,0.08); position: sticky; top: 0; z-index: 100; backdrop-filter: blur(10px);">
      <div
        style="max-width: 1280px; margin: 0 auto; padding: 1.25rem 1.5rem; display: flex; justify-content: space-between; align-items: center; flex-wrap: wrap; gap: 1rem;">
        <div>
          <h1 id="nav-title" class="heading-font"
            style="margin: 0; font-size: 1.875rem; font-weight: 700; letter-spacing: -0.02em;">The Daily Scope Hub</h1>
          <p id="nav-tagline" style="margin: 0.25rem 0 0 0; font-size: 0.875rem; opacity: 0.7;">Your daily dose of
            stories from around the world</p>
        </div>
        <div style="display: flex; gap: 0.5rem; flex-wrap: wrap;"><a href="#" class="nav-link">All</a> <a href="#"
            class="nav-link">Travel</a> <a href="#" class="nav-link">Tech</a> <a href="#" class="nav-link">Lifestyle</a>
          <a href="#" class="nav-link">Food</a> <a href="#" class="nav-link">Stories</a>
        </div>
      </div>
    </nav><!-- Main Content -->
    <main style="max-width: 1280px; margin: 0 auto; padding: 3rem 1.5rem;"><!-- Featured Post -->
      <section style="margin-bottom: 4rem;">
        <div class="featured-card">
          <div class="featured-overlay"><span class="category-badge"
              style="background: rgba(255,255,255,0.25); color: white; backdrop-filter: blur(10px); width: fit-content; margin-bottom: 1rem;">Featured</span>
            <h2 id="featured-title" class="heading-font"
              style="margin: 0 0 1rem 0; font-size: 3rem; font-weight: 700; line-height: 1.1; max-width: 800px;">
              Exploring Hidden Gems in Southeast Asia</h2>
            <p id="featured-excerpt"
              style="margin: 0 0 1.5rem 0; font-size: 1.125rem; opacity: 0.95; max-width: 600px;">Discover breathtaking
              destinations off the beaten path, where authentic culture meets untouched natural beauty.</p><a href="#"
              class="read-more" style="color: white; font-size: 1rem;"> Read Full Story
              <svg width="16" height="16" viewbox="0 0 16 16" fill="none" stroke="currentColor" stroke-width="2"
                stroke-linecap="round">
                <path d="M3 8h10M9 4l4 4-4 4" />
              </svg></a>
          </div>
        </div>
      </section><!-- Latest Posts Grid -->
      <section>
        <h2 class="heading-font" style="margin: 0 0 2rem 0; font-size: 2.25rem; font-weight: 700;">Latest Stories</h2>
        <div style="display: grid; grid-template-columns: repeat(auto-fill, minmax(320px, 1fr)); gap: 2rem;">
          <!-- Post Card 1 -->
          <article class="card">
            <div class="post-image" style="background: linear-gradient(135deg, #f093fb 0%, #f5576c 100%);"></div>
            <div style="padding: 1.75rem;"><span class="category-badge"
                style="background: rgba(217, 119, 6, 0.1); color: var(--primary); margin-bottom: 1rem;">Travel</span>
              <h3 class="heading-font"
                style="margin: 1rem 0 0.75rem 0; font-size: 1.5rem; font-weight: 600; line-height: 1.3;">The Art of Slow
                Travel: Finding Peace in Portugal</h3>
              <p style="margin: 0 0 1.25rem 0; line-height: 1.7; opacity: 0.8; font-size: 0.9375rem;">Embracing the
                rhythm of local life in Lisbon's charming neighborhoods and coastal villages.</p>
              <div style="display: flex; justify-content: space-between; align-items: center;"><span
                  style="font-size: 0.875rem; opacity: 0.6;">5 min read</span> <a href="#" class="read-more"> Read More
                  <svg width="14" height="14" viewbox="0 0 16 16" fill="none" stroke="currentColor" stroke-width="2"
                    stroke-linecap="round">
                    <path d="M3 8h10M9 4l4 4-4 4" />
                  </svg></a>
              </div>
            </div>
          </article><!-- Post Card 2 -->
          <article class="card">
            <div class="post-image" style="background: linear-gradient(135deg, #4facfe 0%, #00f2fe 100%);"></div>
            <div style="padding: 1.75rem;"><span class="category-badge"
                style="background: rgba(99, 102, 241, 0.1); color: var(--secondary); margin-bottom: 1rem;">Tech</span>
              <h3 class="heading-font"
                style="margin: 1rem 0 0.75rem 0; font-size: 1.5rem; font-weight: 600; line-height: 1.3;">AI in Everyday
                Life: Beyond the Hype</h3>
              <p style="margin: 0 0 1.25rem 0; line-height: 1.7; opacity: 0.8; font-size: 0.9375rem;">How artificial
                intelligence is quietly transforming our daily routines in unexpected ways.</p>
              <div style="display: flex; justify-content: space-between; align-items: center;"><span
                  style="font-size: 0.875rem; opacity: 0.6;">7 min read</span> <a href="#" class="read-more"> Read More
                  <svg width="14" height="14" viewbox="0 0 16 16" fill="none" stroke="currentColor" stroke-width="2"
                    stroke-linecap="round">
                    <path d="M3 8h10M9 4l4 4-4 4" />
                  </svg></a>
              </div>
            </div>
          </article><!-- Post Card 3 -->
          <article class="card">
            <div class="post-image" style="background: linear-gradient(135deg, #fa709a 0%, #fee140 100%);"></div>
            <div style="padding: 1.75rem;"><span class="category-badge"
                style="background: rgba(217, 119, 6, 0.1); color: var(--primary); margin-bottom: 1rem;">Food</span>
              <h3 class="heading-font"
                style="margin: 1rem 0 0.75rem 0; font-size: 1.5rem; font-weight: 600; line-height: 1.3;">Sourdough
                Secrets from San Francisco Bakers</h3>
              <p style="margin: 0 0 1.25rem 0; line-height: 1.7; opacity: 0.8; font-size: 0.9375rem;">Master the ancient
                art of bread making with tips from the city's most beloved bakeries.</p>
              <div style="display: flex; justify-content: space-between; align-items: center;"><span
                  style="font-size: 0.875rem; opacity: 0.6;">6 min read</span> <a href="#" class="read-more"> Read More
                  <svg width="14" height="14" viewbox="0 0 16 16" fill="none" stroke="currentColor" stroke-width="2"
                    stroke-linecap="round">
                    <path d="M3 8h10M9 4l4 4-4 4" />
                  </svg></a>
              </div>
            </div>
          </article><!-- Post Card 4 -->
          <article class="card">
            <div class="post-image" style="background: linear-gradient(135deg, #a8edea 0%, #fed6e3 100%);"></div>
            <div style="padding: 1.75rem;"><span class="category-badge"
                style="background: rgba(99, 102, 241, 0.1); color: var(--secondary); margin-bottom: 1rem;">Lifestyle</span>
              <h3 class="heading-font"
                style="margin: 1rem 0 0.75rem 0; font-size: 1.5rem; font-weight: 600; line-height: 1.3;">Minimalist
                Living: Less Stuff, More Life</h3>
              <p style="margin: 0 0 1.25rem 0; line-height: 1.7; opacity: 0.8; font-size: 0.9375rem;">A practical guide
                to decluttering your space and reclaiming your time and mental energy.</p>
              <div style="display: flex; justify-content: space-between; align-items: center;"><span
                  style="font-size: 0.875rem; opacity: 0.6;">4 min read</span> <a href="#" class="read-more"> Read More
                  <svg width="14" height="14" viewbox="0 0 16 16" fill="none" stroke="currentColor" stroke-width="2"
                    stroke-linecap="round">
                    <path d="M3 8h10M9 4l4 4-4 4" />
                  </svg></a>
              </div>
            </div>
          </article><!-- Post Card 5 -->
          <article class="card">
            <div class="post-image" style="background: linear-gradient(135deg, #ff9a9e 0%, #fecfef 100%);"></div>
            <div style="padding: 1.75rem;"><span class="category-badge"
                style="background: rgba(217, 119, 6, 0.1); color: var(--primary); margin-bottom: 1rem;">Stories</span>
              <h3 class="heading-font"
                style="margin: 1rem 0 0.75rem 0; font-size: 1.5rem; font-weight: 600; line-height: 1.3;">A Letter to My
                Younger Self</h3>
              <p style="margin: 0 0 1.25rem 0; line-height: 1.7; opacity: 0.8; font-size: 0.9375rem;">Reflections on
                growth, failure, and the wisdom that only comes with time and experience.</p>
              <div style="display: flex; justify-content: space-between; align-items: center;"><span
                  style="font-size: 0.875rem; opacity: 0.6;">8 min read</span> <a href="#" class="read-more"> Read More
                  <svg width="14" height="14" viewbox="0 0 16 16" fill="none" stroke="currentColor" stroke-width="2"
                    stroke-linecap="round">
                    <path d="M3 8h10M9 4l4 4-4 4" />
                  </svg></a>
              </div>
            </div>
          </article><!-- Post Card 6 -->
          <article class="card">
            <div class="post-image" style="background: linear-gradient(135deg, #ffecd2 0%, #fcb69f 100%);"></div>
            <div style="padding: 1.75rem;"><span class="category-badge"
                style="background: rgba(99, 102, 241, 0.1); color: var(--secondary); margin-bottom: 1rem;">Tech</span>
              <h3 class="heading-font"
                style="margin: 1rem 0 0.75rem 0; font-size: 1.5rem; font-weight: 600; line-height: 1.3;">The Future of
                Remote Work Tools</h3>
              <p style="margin: 0 0 1.25rem 0; line-height: 1.7; opacity: 0.8; font-size: 0.9375rem;">Exploring
                innovative platforms that are reshaping how distributed teams collaborate and connect.</p>
              <div style="display: flex; justify-content: space-between; align-items: center;"><span
                  style="font-size: 0.875rem; opacity: 0.6;">5 min read</span> <a href="#" class="read-more"> Read More
                  <svg width="14" height="14" viewbox="0 0 16 16" fill="none" stroke="currentColor" stroke-width="2"
                    stroke-linecap="round">
                    <path d="M3 8h10M9 4l4 4-4 4" />
                  </svg></a>
              </div>
            </div>
          </article>
        </div>
      </section>
    </main><!-- Footer -->
    <footer style="background: var(--surface); border-top: 1px solid rgba(0,0,0,0.08); margin-top: 5rem;">
      <div style="max-width: 1280px; margin: 0 auto; padding: 3rem 1.5rem;">
        <div
          style="display: grid; grid-template-columns: repeat(auto-fit, minmax(250px, 1fr)); gap: 3rem; margin-bottom: 2.5rem;">
          <div>
            <h3 class="heading-font" style="margin: 0 0 1rem 0; font-size: 1.5rem; font-weight: 700;">The Daily Scope
              Hub</h3>
            <p style="margin: 0; opacity: 0.7; line-height: 1.7; font-size: 0.9375rem;">Curating the world's most
              interesting stories, one post at a time.</p>
          </div>
          <div>
            <h4 style="margin: 0 0 1rem 0; font-weight: 600; font-size: 1rem;">Categories</h4>
            <ul style="list-style: none; padding: 0; margin: 0;">
              <li style="margin-bottom: 0.625rem;"><a href="#"
                  style="color: inherit; text-decoration: none; opacity: 0.7; transition: opacity 0.2s; font-size: 0.9375rem;"
                  onmouseover="this.style.opacity='1'" onmouseout="this.style.opacity='0.7'">Travel</a></li>
              <li style="margin-bottom: 0.625rem;"><a href="#"
                  style="color: inherit; text-decoration: none; opacity: 0.7; transition: opacity 0.2s; font-size: 0.9375rem;"
                  onmouseover="this.style.opacity='1'" onmouseout="this.style.opacity='0.7'">Technology</a></li>
              <li style="margin-bottom: 0.625rem;"><a href="#"
                  style="color: inherit; text-decoration: none; opacity: 0.7; transition: opacity 0.2s; font-size: 0.9375rem;"
                  onmouseover="this.style.opacity='1'" onmouseout="this.style.opacity='0.7'">Lifestyle</a></li>
              <li style="margin-bottom: 0.625rem;"><a href="#"
                  style="color: inherit; text-decoration: none; opacity: 0.7; transition: opacity 0.2s; font-size: 0.9375rem;"
                  onmouseover="this.style.opacity='1'" onmouseout="this.style.opacity='0.7'">Food</a></li>
            </ul>
          </div>
          <div>
            <h4 style="margin: 0 0 1rem 0; font-weight: 600; font-size: 1rem;">Connect</h4>
            <ul style="list-style: none; padding: 0; margin: 0;">
              <li style="margin-bottom: 0.625rem;"><a href="#" target="_blank" rel="noopener noreferrer"
                  style="color: inherit; text-decoration: none; opacity: 0.7; transition: opacity 0.2s; font-size: 0.9375rem;"
                  onmouseover="this.style.opacity='1'" onmouseout="this.style.opacity='0.7'">Twitter</a></li>
              <li style="margin-bottom: 0.625rem;"><a href="#" target="_blank" rel="noopener noreferrer"
                  style="color: inherit; text-decoration: none; opacity: 0.7; transition: opacity 0.2s; font-size: 0.9375rem;"
                  onmouseover="this.style.opacity='1'" onmouseout="this.style.opacity='0.7'">Instagram</a></li>
              <li style="margin-bottom: 0.625rem;"><a href="#" target="_blank" rel="noopener noreferrer"
                  style="color: inherit; text-decoration: none; opacity: 0.7; transition: opacity 0.2s; font-size: 0.9375rem;"
                  onmouseover="this.style.opacity='1'" onmouseout="this.style.opacity='0.7'">Newsletter</a></li>
            </ul>
          </div>
        </div>
        <div style="padding-top: 2rem; border-top: 1px solid rgba(0,0,0,0.08); text-align: center;">
          <p id="footer-copyright" style="margin: 0; opacity: 0.6; font-size: 0.875rem;">© 2024 The Daily Scope Hub. All
            rights reserved.</p>
        </div>
      </div>
    </footer>
  </div>
  <script>
    const defaultConfig = {
      background_color: '#fdfcfb',
      surface_color: '#ffffff',
      text_color: '#1a1a1a',
      primary_color: '#d97706',
      secondary_color: '#6366f1',
      font_family: 'Inter',
      font_size: 16,
      blog_title: 'The Daily Scope Hub',
      tagline: 'Your daily dose of stories from around the world',
      featured_title: 'Exploring Hidden Gems in Southeast Asia',
      featured_excerpt: 'Discover breathtaking destinations off the beaten path, where authentic culture meets untouched natural beauty.',
      footer_text: '© 2024 The Daily Scope Hub. All rights reserved.'
    };

    async function onConfigChange(config) {
      const root = document.documentElement;
      root.style.setProperty('--background', config.background_color || defaultConfig.background_color);
      root.style.setProperty('--surface', config.surface_color || defaultConfig.surface_color);
      root.style.setProperty('--text', config.text_color || defaultConfig.text_color);
      root.style.setProperty('--primary', config.primary_color || defaultConfig.primary_color);
      root.style.setProperty('--secondary', config.secondary_color || defaultConfig.secondary_color);

      const customFont = config.font_family || defaultConfig.font_family;
      const baseSize = config.font_size || defaultConfig.font_size;

      document.body.style.fontFamily = `${customFont}, -apple-system, BlinkMacSystemFont, sans-serif`;
      document.body.style.fontSize = `${baseSize}px`;

      const headings = document.querySelectorAll('.heading-font');
      headings.forEach(h => {
        h.style.fontFamily = `'Crimson Pro', ${customFont}, Georgia, serif`;
      });

      document.getElementById('nav-title').textContent = config.blog_title || defaultConfig.blog_title;
      document.getElementById('nav-tagline').textContent = config.tagline || defaultConfig.tagline;
      document.getElementById('featured-title').textContent = config.featured_title || defaultConfig.featured_title;
      document.getElementById('featured-excerpt').textContent = config.featured_excerpt || defaultConfig.featured_excerpt;
      document.getElementById('footer-copyright').textContent = config.footer_text || defaultConfig.footer_text;
    }

    function mapToCapabilities(config) {
      return {
        recolorables: [
          {
            get: () => config.background_color || defaultConfig.background_color,
            set: (value) => {
              config.background_color = value;
              window.elementSdk.setConfig({ background_color: value });
            }
          },
          {
            get: () => config.surface_color || defaultConfig.surface_color,
            set: (value) => {
              config.surface_color = value;
              window.elementSdk.setConfig({ surface_color: value });
            }
          },
          {
            get: () => config.text_color || defaultConfig.text_color,
            set: (value) => {
              config.text_color = value;
              window.elementSdk.setConfig({ text_color: value });
            }
          },
          {
            get: () => config.primary_color || defaultConfig.primary_color,
            set: (value) => {
              config.primary_color = value;
              window.elementSdk.setConfig({ primary_color: value });
            }
          },
          {
            get: () => config.secondary_color || defaultConfig.secondary_color,
            set: (value) => {
              config.secondary_color = value;
              window.elementSdk.setConfig({ secondary_color: value });
            }
          }
        ],
        borderables: [],
        fontEditable: {
          get: () => config.font_family || defaultConfig.font_family,
          set: (value) => {
            config.font_family = value;
            window.elementSdk.setConfig({ font_family: value });
          }
        },
        fontSizeable: {
          get: () => config.font_size || defaultConfig.font_size,
          set: (value) => {
            config.font_size = value;
            window.elementSdk.setConfig({ font_size: value });
          }
        }
      };
    }

    function mapToEditPanelValues(config) {
      return new Map([
        ['blog_title', config.blog_title || defaultConfig.blog_title],
        ['tagline', config.tagline || defaultConfig.tagline],
        ['featured_title', config.featured_title || defaultConfig.featured_title],
        ['featured_excerpt', config.featured_excerpt || defaultConfig.featured_excerpt],
        ['footer_text', config.footer_text || defaultConfig.footer_text]
      ]);
    }

    if (window.elementSdk) {
      window.elementSdk.init({
        defaultConfig,
        onConfigChange,
        mapToCapabilities,
        mapToEditPanelValues
      });
    }
  </script>
  <script>(function () { function c() { var b = a.contentDocument || a.contentWindow.document; if (b) { var d = b.createElement('script'); d.innerHTML = "window.__CF$cv$params={r:'9c16e79513cc90d6',t:'MTc2ODk5OTQ4NC4wMDAwMDA='};var a=document.createElement('script');a.nonce='';a.src='/cdn-cgi/challenge-platform/scripts/jsd/main.js';document.getElementsByTagName('head')[0].appendChild(a);"; b.getElementsByTagName('head')[0].appendChild(d) } } if (document.body) { var a = document.createElement('iframe'); a.height = 1; a.width = 1; a.style.position = 'absolute'; a.style.top = 0; a.style.left = 0; a.style.border = 'none'; a.style.visibility = 'hidden'; document.body.appendChild(a); if ('loading' !== document.readyState) c(); else if (window.addEventListener) document.addEventListener('DOMContentLoaded', c); else { var e = document.onreadystatechange || function () { }; document.onreadystatechange = function (b) { e(b); 'loading' !== document.readyState && (document.onreadystatechange = e, c()) } } } })();</script>
</body>

</html>
