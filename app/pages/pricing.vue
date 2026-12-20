<script setup>
definePageMeta({ slug: 'pricing' });
useHead({
  title: 'Subscriptions and rates: Anther Flower Studio',
  meta: [
    { name: 'description', content: 'Weekly or fortnightly flower subscriptions from Anther in Philadelphia: the Posy, the Armful, the Statement, and the Studio plan for offices and events. Skip any week.' },
  ],
});
const site = useAppConfig();
</script>

<template>
<main id="main">
    <section class="pagehead wrap" aria-labelledby="page-title">
      <div class="runhead"><span>Anther Weekly, No. 39</span><span>Subscriber rates</span><span>p. 14</span></div>
      <div class="pagehead__grid">
        <div>
          <p class="kicker">Subscriptions</p>
          <h1 id="page-title">Subscribe to the <em>season.</em></h1>
        </div>
        <div>
          <p class="lede">One arrangement, designed each Tuesday from what the farms cut on Monday. Weekly or every other week, with any week skipped before Sunday night.</p>
          <div class="toggle" role="group" aria-label="Delivery frequency">
            <button type="button" data-billing="weekly" aria-pressed="true">Weekly</button>
            <button type="button" data-billing="fortnightly" aria-pressed="false">Fortnightly</button>
          </div>
          <p class="toggle-note" id="billing-note" aria-live="polite">Weekly: a new arrangement every Wednesday.</p>
        </div>
      </div>
    </section>

    <section class="section section--flush" id="plans" aria-labelledby="plans-title">
      <div class="wrap">
        <h2 class="visually-hidden" id="plans-title">Plans</h2>
        <p class="cutline label">
          <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.6" aria-hidden="true"><circle cx="6" cy="6" r="3"/><circle cx="6" cy="18" r="3"/><path d="M8.5 7.5 20 17M8.5 16.5 20 7"/></svg>
          Cut along the line and pick a size
        </p>
        <div class="plans">
          <article class="plan" aria-labelledby="plan-posy">
            <p class="plan__no">No. 1</p>
            <h2 id="plan-posy">The Posy</h2>
            <p class="plan__desc muted">About 12 stems, hand-tied. A kitchen table, a desk, a bedside.</p>
            <p class="plan__price"><sup>$</sup><span data-weekly="45" data-fortnightly="52">45</span></p>
            <p class="plan__per" data-cadence>per delivery, every Wednesday</p>
            <ul><li>12 or so seasonal stems</li><li>Paper wrap and a water pouch</li><li>Care card and flower food</li><li>Skip or pause any week</li><li>10% off workshops</li></ul>
            <a class="btn btn--line" href="/contact/">Choose the Posy</a>
          </article>
          <article class="plan plan--featured" aria-labelledby="plan-armful">
            <span class="plan__flag">Most kept</span>
            <p class="plan__no">No. 2</p>
            <h2 id="plan-armful">The <em>Armful</em></h2>
            <p class="plan__desc">About 25 stems. Big enough to split into two jars, which most people do.</p>
            <p class="plan__price"><sup>$</sup><span data-weekly="75" data-fortnightly="85">75</span></p>
            <p class="plan__per" data-cadence>per delivery, every Wednesday</p>
            <ul><li>25 or so seasonal stems</li><li>Glass vase with your first box</li><li>Palette notes: tell us "no orange"</li><li>Last week's stems composted</li><li>10% off workshops</li></ul>
            <a class="btn btn--pollen" href="/contact/">Choose the Armful <span class="arrow" aria-hidden="true">&rarr;</span></a>
          </article>
          <article class="plan" aria-labelledby="plan-statement">
            <p class="plan__no">No. 3</p>
            <h2 id="plan-statement">The Statement</h2>
            <p class="plan__desc muted">About 45 stems, arranged in a ceramic vase we swap each month.</p>
            <p class="plan__price"><sup>$</sup><span data-weekly="125" data-fortnightly="140">125</span></p>
            <p class="plan__per" data-cadence>per delivery, every Wednesday</p>
            <ul><li>45 or so seasonal stems</li><li>Arranged, not wrapped</li><li>Ceramic vase, swapped monthly</li><li>Palette notes and a first look</li><li>20% off workshops</li></ul>
            <a class="btn btn--line" href="/contact/">Choose the Statement</a>
          </article>
          <article class="plan" aria-labelledby="plan-studio">
            <p class="plan__no">No. 4</p>
            <h2 id="plan-studio">The Studio</h2>
            <p class="plan__desc muted">For offices, restaurants and hotels. Placed and refreshed on site.</p>
            <p class="plan__price"><sup>$</sup><span data-weekly="240" data-fortnightly="270">240</span></p>
            <p class="plan__per" data-cadence>per delivery, every Wednesday</p>
            <ul><li>60 stems and up, to your rooms</li><li>Vessels loaned and styled</li><li>Refreshed in person midweek</li><li>10% credit on events</li><li>20% off team workshops</li></ul>
            <a class="btn btn--line" href="/contact/">Talk to the studio</a>
          </article>
        </div>
      </div>
    </section>

    <section class="section band-2" aria-labelledby="compare-title">
      <div class="wrap">
        <p class="kicker">Side by side</p>
        <h2 class="section-title" id="compare-title">What's in <em>each box.</em></h2>
        <div class="table-wrap" role="region" aria-labelledby="compare-title" tabindex="0">
          <table class="compare">
            <thead>
              <tr><th scope="col"><span class="visually-hidden">Feature</span></th><th scope="col">Posy</th><th scope="col" class="is-feat">Armful</th><th scope="col">Statement</th><th scope="col">Studio</th></tr>
            </thead>
            <tbody>
              <tr><th scope="row">Stems per delivery</th><td>About 12</td><td class="is-feat">About 25</td><td>About 45</td><td>60 and up</td></tr>
              <tr><th scope="row">Arrives as</th><td>Hand-tied, in paper</td><td class="is-feat">Hand-tied, in paper</td><td>Arranged in a vase</td><td>Placed in your rooms</td></tr>
              <tr><th scope="row">Vase</th><td>Bring your own</td><td class="is-feat">Glass, with box one</td><td>Ceramic, swapped monthly</td><td>Loaned and styled</td></tr>
              <tr><th scope="row">Delivery area</th><td>12 miles of the studio</td><td class="is-feat">12 miles of the studio</td><td>12 miles of the studio</td><td>City and Main Line</td></tr>
              <tr><th scope="row">Skip or pause any week</th><td><span class="yes">Yes</span></td><td class="is-feat"><span class="yes">Yes</span></td><td><span class="yes">Yes</span></td><td><span class="yes">Yes</span></td></tr>
              <tr><th scope="row">Palette notes</th><td>No</td><td class="is-feat"><span class="yes">Yes</span></td><td><span class="yes">Yes, plus a first look</span></td><td><span class="yes">Yes, by room</span></td></tr>
              <tr><th scope="row">Compost pickup</th><td>No</td><td class="is-feat"><span class="yes">Yes</span></td><td><span class="yes">Yes</span></td><td><span class="yes">Yes</span></td></tr>
              <tr><th scope="row">Workshop discount</th><td>10%</td><td class="is-feat">10%</td><td>20%</td><td>20%, whole team</td></tr>
              <tr><th scope="row">Event credit</th><td>No</td><td class="is-feat">No</td><td>5%</td><td>10%</td></tr>
            </tbody>
          </table>
        </div>
      </div>
    </section>

    <section class="section on-dark" aria-labelledby="week-title">
      <div class="wrap">
        <p class="kicker">How a week works</p>
        <h2 class="section-title" id="week-title">Cut Monday. <em>Yours by Wednesday.</em></h2>
        <ol class="week">
          <li><b>Sunday</b>Last call. Skip, pause, change size or leave a palette note before 9pm.</li>
          <li><b>Monday</b>Fourteen farms cut at dawn. We collect by noon and write the market report.</li>
          <li><b>Tuesday</b>Everything rests in cool water overnight, then we design and tie every box.</li>
          <li><b>Wednesday</b>Doorstep delivery between 8am and 2pm, with a text when we're close.</li>
        </ol>
      </div>
    </section>

    <section class="section" id="faq" aria-labelledby="faq-title">
      <div class="wrap faq">
        <div>
          <p class="kicker">Questions</p>
          <h2 class="section-title" id="faq-title">Before you <em>subscribe.</em></h2>
          <img src="/assets/img/faq-tulips.jpg" alt="A white jug of white tulips on a wooden bedside table in soft morning light" width="1600" height="1182" loading="lazy">
        </div>
        <div>
          <details open><summary>Where do you deliver?</summary><p>Anywhere within twelve miles of the studio in Kensington, which covers most of Philadelphia, Camden and the nearer suburbs. The Studio plan also reaches Center City offices and the Main Line. Enter your address at checkout and we will tell you straight away.</p></details>
          <details><summary>Can I skip a week?</summary><p>Yes, as often as you like. Skip, pause, or change size from your account before 9pm on Sunday and that Wednesday is not charged. Going away for a month? Pause and we will hold your place.</p></details>
          <details><summary>How do I make them last?</summary><p>Every box comes with a care card for that week's stems. The short version: recut the stems at an angle, use cool clean water, change it every two days, and keep them away from the fruit bowl and the radiator.</p></details>
          <details><summary>Do I need a vase?</summary><p>The Posy and Armful arrive tied, in a water pouch, so you will need something to put them in. Armful subscribers get a glass vase with their first box. The Statement arrives in a ceramic vase that we collect and swap each month.</p></details>
          <details><summary>What if a flower isn't available?</summary><p>That is the whole idea. We never promise specific stems, only the size, the season and your palette notes. If a frost takes the dahlias, you get what survived it, and the market report tells you why.</p></details>
          <details><summary>Can I send a subscription as a gift?</summary><p>Yes. Choose four, eight or twelve deliveries, add a handwritten card, and we will send the first box on the date you pick. Gifts never renew by themselves.</p></details>
          <details><summary>How do I cancel?</summary><p>From your account, any time, with no fee. If you cancel after Sunday night, the coming Wednesday still goes out.</p></details>
        </div>
      </div>
    </section>

    <section class="section band-delph cta" aria-labelledby="cta-title">
      <div class="wrap cta__in">
        <div>
          <h2 id="cta-title">Still deciding? <em>Start small.</em></h2>
          <p>Most Armful subscribers began with a Posy. Change size any week before Sunday night, no forms, no fees.</p>
          <div class="btn-row">
            <a class="btn btn--pollen" href="#plans">Pick a size <span class="arrow" aria-hidden="true">&rarr;</span></a>
            <a class="btn btn--ghost-light" href="/#season">See this week's stems</a>
          </div>
        </div>
        <img class="cta__art" src="/assets/img/dahlia.svg" alt="" width="220" height="330">
      </div>
    </section>
  </main>
</template>
