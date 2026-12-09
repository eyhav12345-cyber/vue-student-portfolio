<template>
  <section class="hero page-wrap">
    <div class="hero-copy">
      <p class="eyebrow"><span class="status-dot"></span> WELCOME TO MY PORTFOLIO</p>
      <h1>Learning today.<br /><span>Building tomorrow.</span></h1>
      <p class="hero-text">
        Hello! I'm a student passionate about technology, web development,
        and turning creative ideas into useful digital experiences.
      </p>
      <div class="hero-actions">
        <RouterLink class="btn btn-primary" to="/projects">Explore my work <span>↗</span></RouterLink>
        <RouterLink class="btn btn-secondary" to="/about">More about me</RouterLink>
      </div>
      <div class="quick-facts">
        <div><strong>03</strong><span>Website pages</span></div>
        <div><strong>Vue 3</strong><span>Main framework</span></div>
        <div><strong>2026</strong><span>Learning year</span></div>
      </div>
    </div>
    <div class="hero-art" aria-label="Decorative abstract portfolio illustration">
      <div class="art-orbit orbit-one"></div>
      <div class="art-orbit orbit-two"></div>
      <div class="art-card">
        <div class="art-card-top"><span></span><span></span><span></span><b>MY SPACE</b></div>
        <div class="art-code"><i>01</i><span class="code-purple">const</span> <span class="code-blue">dream</span> = <span class="code-green">'create'</span><br /><i>02</i><span class="code-purple">while</span> (learning) {<br /><i>03</i>&nbsp;&nbsp;buildSomething();<br /><i>04</i>}</div>
        <div class="art-footer"><span>● AVAILABLE TO LEARN</span><span>✳</span></div>
      </div>
      <div class="floating-chip chip-one">✦ Creative ideas</div>
      <div class="floating-chip chip-two"> &lt;/&gt; Developer</div>
    </div>
  </section>
  <section class="bottom-note page-wrap">
    <span class="note-icon">✳</span>
    <p><strong>A little about this website</strong><br />This portfolio has three pages connected with Vue Router. Explore the navigation to learn more.</p>
    <RouterLink to="/about">Discover more ↗</RouterLink>
  </section>
</template>
