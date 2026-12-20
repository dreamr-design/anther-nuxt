<script setup>
const site = useAppConfig();
const route = useRoute();
useHead({
  script: [
    site.chatsy_agent_id && { src: 'https://cdn.jsdelivr.net/npm/chatsy@latest/dist/chatsy.min.js', 'data-agent-id': site.chatsy_agent_id, 'data-button-background-color': '#2433c9', 'data-button-text-color': '#FFFFFF', tagPosition: 'bodyClose' },
    site.slapform_form_id && { src: 'https://cdn.jsdelivr.net/npm/slapform@latest/dist/slapform.min.js', defer: true, tagPosition: 'bodyClose' },
  ].filter(Boolean),
});
</script>

<template>
<div>
<a class="skip" href="#main">Skip to content</a>

  <header class="site-header">
    <div class="wrap site-header__in">
      <a class="logo" href="/" aria-label="Anther Flower Studio, home">
        <span class="logo__word">Anther</span><span class="logo__sub">Flower studio</span>
      </a>
      <button class="nav-toggle" type="button" aria-expanded="false" aria-controls="site-nav">Menu <span aria-hidden="true">+</span></button>
      <nav class="nav" id="site-nav" aria-label="Main">
        <ul>
          <li><a href="/" :aria-current="route.meta.slug === 'index' ? 'page' : null">This week</a></li>
          <li><a href="/pricing/" :aria-current="route.meta.slug === 'pricing' ? 'page' : null">Subscriptions</a></li>
          <li><a href="/about/" :aria-current="route.meta.slug === 'about' ? 'page' : null">The studio</a></li>
          <li><a href="/blog/" :aria-current="route.meta.slug === 'blog' ? 'page' : null">Journal</a></li>
          <li><a href="/contact/" :aria-current="route.meta.slug === 'contact' ? 'page' : null">Contact</a></li>
        </ul>
        <a class="btn" href="/pricing/#plans">Subscribe <span class="arrow" aria-hidden="true">&rarr;</span></a>
      </nav>
    </div>
  </header>
<slot />
<footer class="site-footer">
    <div class="wrap">
      <div class="footer__grid">
        <div><p class="footer__blurb">A flower studio in Kensington, Philadelphia. Everything we sell was growing within sixty miles of the shop this Monday.</p></div>
        <div><h2>Read</h2><ul><li><a href="/">This week</a></li><li><a href="/pricing/">Subscriptions</a></li><li><a href="/about/">The studio</a></li><li><a href="/blog/">Journal</a></li><li><a href="/contact/">Contact</a></li></ul></div>
        <div><h2>Studio</h2><ul><li>Tue to Sat, 9am to 6pm</li><li>Kensington, Philadelphia</li><li>Deliveries every Wednesday</li></ul></div>
        <div><h2>Write to us</h2><ul><li><a href="mailto:support@dreamr.design">support@dreamr.design</a></li><li><a href="/contact/">Weddings and events</a></li><li><a href="/#workshops">Workshops</a></li></ul></div>
      </div>
      <p class="footer__word" aria-hidden="true">Anther</p>
      <div class="footer__legal"><span>&copy; {{ new Date().getFullYear() }} Anther Flower Studio. All rights reserved.</span><span>Grown close. Cut Monday. Yours by Wednesday.</span></div>
      <p class="theme-credit">Free theme by <a href="https://dreamr-design.github.io/dreamr-web" rel="noopener">Dreamr</a>. Built with <a href="https://chatsy.ai" rel="noopener">Chatsy AI chat</a> and <a href="https://slapform.com" rel="noopener">Slapform forms</a>.</p>
    </div>
  </footer>



</div>
</template>
