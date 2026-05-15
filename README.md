:root {
  --bg: #f4ede7;
  --bg-deep: #e9ddd3;
  --panel: rgba(255, 250, 246, 0.72);
  --panel-strong: rgba(43, 26, 20, 0.92);
  --text: #241713;
  --muted: #7f685e;
  --line: rgba(76, 47, 35, 0.12);
  --accent: #b4876b;
  --accent-deep: #8f644d;
  --champagne: #d6b89a;
  --shadow: 0 24px 70px rgba(78, 45, 30, 0.14);
  --radius-xl: 32px;
  --radius-lg: 24px;
  --radius-md: 18px;
}

* {
  box-sizing: border-box;
}

html {
  scroll-behavior: smooth;
}

body {
  margin: 0;
  font-family: "Noto Sans SC", sans-serif;
  color: var(--text);
  background:
    radial-gradient(circle at top left, rgba(255, 255, 255, 0.82), transparent 32%),
    radial-gradient(circle at 85% 15%, rgba(212, 171, 140, 0.34), transparent 24%),
    linear-gradient(180deg, #f8f3ef 0%, var(--bg) 40%, #efe5dd 100%);
}

body::before {
  content: "";
  position: fixed;
  inset: 0;
  background-image:
    linear-gradient(rgba(255, 255, 255, 0.12) 1px, transparent 1px),
    linear-gradient(90deg, rgba(255, 255, 255, 0.12) 1px, transparent 1px);
  background-size: 120px 120px;
  mask-image: linear-gradient(180deg, rgba(0, 0, 0, 0.24), transparent 70%);
  pointer-events: none;
  z-index: -1;
}

.site-shell {
  width: min(1200px, calc(100% - 32px));
  margin: 20px auto 32px;
}

.topbar {
  position: sticky;
  top: 16px;
  z-index: 10;
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 24px;
  padding: 16px 24px;
  background: rgba(255, 248, 243, 0.76);
  backdrop-filter: blur(18px);
  border: 1px solid rgba(255, 255, 255, 0.7);
  border-radius: 999px;
  box-shadow: 0 12px 40px rgba(88, 57, 41, 0.08);
}

.brand {
  display: flex;
  align-items: center;
  gap: 14px;
  color: var(--text);
  text-decoration: none;
}

.brand-mark {
  display: grid;
  place-items: center;
  width: 44px;
  height: 44px;
  border-radius: 50%;
  color: #fff8f1;
  background: linear-gradient(135deg, #2c1b15, #9f7159 70%, #d8b597);
  font-family: "Cormorant Garamond", serif;
  font-size: 1.5rem;
  box-shadow: 0 10px 28px rgba(100, 66, 48, 0.24);
}

.brand-text {
  display: flex;
  flex-direction: column;
}

.brand-text strong,
.section-heading h2,
.hero h1,
.hero-visual h2,
.portfolio-copy h3,
