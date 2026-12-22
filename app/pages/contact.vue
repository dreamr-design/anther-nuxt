<script setup>
definePageMeta({ slug: 'contact' });
useHead({
  title: 'Write to the studio: Anther Flower Studio',
  meta: [
    { name: 'description', content: 'Write to Anther Flower Studio about a subscription, a wedding, an event or a workshop seat. Find the Coral Street studio in Kensington, Philadelphia, its hours and delivery days.' },
  ],
});
const site = useAppConfig();
</script>

<template>
<main id="main">
    <section class="pagehead wrap" aria-labelledby="page-title">
      <div class="runhead"><span>Anther Weekly, No. 39</span><span>Letters to the studio</span><span>p. 30</span></div>
      <div class="pagehead__grid">
        <div>
          <p class="kicker">Contact</p>
          <h1 id="page-title">Write to <em>the studio.</em></h1>
        </div>
        <p class="lede">A subscription question, a wedding date, a seat at a workshop, or a stem you want to know more about. Every letter is read at the bench on Coral Street, and answered within two working days.</p>
      </div>
    </section>

    <section class="section section--flush" aria-labelledby="reply-title">
      <div class="wrap contact">
        <div>
          <p class="cutline label">
            <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.6" aria-hidden="true"><circle cx="6" cy="6" r="3"/><circle cx="6" cy="18" r="3"/><path d="M8.5 7.5 20 17M8.5 16.5 20 7"/></svg>
            Fill in, cut along the line, send
          </p>
          <form class="reply" aria-labelledby="reply-title" data-slapform-success="Your letter is on the bench. One of us will write back within two working days, usually sooner if the flowers are quiet." :action="site.slapform_form_id ? `https://api.slapform.com/${site.slapform_form_id}` : null" method="POST" data-slapform>
<input class="slap-honey" type="text" name="slap_honey" tabindex="-1" autocomplete="off" aria-hidden="true">
            <p class="reply__stamp" aria-hidden="true">Reply<br>paid<small>No. 39</small></p>
            <p class="plan__no">Reply card</p>
            <h2 id="reply-title">Dear <em>Anther,</em></h2>
            <div class="field-row">
              <div class="field">
                <label for="contact-name">Your name</label>
                <input id="contact-name" name="name" type="text" autocomplete="name" required>
              </div>
              <div class="field">
                <label for="contact-email">Your email</label>
                <input id="contact-email" name="email" type="email" autocomplete="email" required placeholder="you@example.com">
              </div>
            </div>
            <div class="field">
              <label for="contact-message">Your letter</label>
              <textarea id="contact-message" name="message" rows="7" required placeholder="We are getting married on 17 October 2027 at the Fairmount boathouse. Could you tell us what will be growing?"></textarea>
            </div>
            <button class="btn" type="submit">Send the letter <span class="arrow" aria-hidden="true">&rarr;</span></button>
            <p class="form-status" role="status"></p>
          </form>
        </div>

        <aside class="visit" aria-labelledby="visit-title">
          <figure class="visit__photo">
            <img src="/assets/img/story-stall.jpg" alt="A flower stall on a stone street: roses and spray roses in wicker baskets and white crates, heather in pots, and a chalkboard price list" width="1600" height="1068" loading="lazy">
          </figure>
          <h2 id="visit-title">Find <em>the studio.</em></h2>
          <dl class="visit__list">
            <div><dt>Studio</dt><dd>The old Keystone print works, 1140 Coral Street, Kensington, Philadelphia 19125. The green door on the loading dock.</dd></div>
            <div><dt>Hours</dt><dd>Tuesday to Saturday, 9am to 6pm. Sundays are workshops only.</dd></div>
            <div><dt>Telephone</dt><dd><a href="tel:+12155550139">(215) 555-0139</a>, answered at the bench</dd></div>
            <div><dt>Email</dt><dd><a href="mailto:support@dreamrdesign.com">support@dreamrdesign.com</a></dd></div>
            <div><dt>Deliveries</dt><dd>Every Wednesday, 8am to 2pm, within twelve miles of the studio.</dd></div>
          </dl>
        </aside>
      </div>
    </section>

    <section class="section band-2" aria-labelledby="desks-title">
      <div class="wrap">
        <div class="runhead"><span>Anther Weekly, No. 39</span><span>Who reads what</span><span>p. 31</span></div>
        <h2 class="section-title" id="desks-title">Which bench your <em>letter lands on.</em></h2>
        <div class="values">
          <article><h3>Subscriptions</h3><p>Sizes, skipped weeks, palette notes and gift boxes go to Wren Halvorsen, who also drives Wednesday. Write before Sunday night and it counts for this week.</p></article>
          <article><h3>Weddings and events</h3><p>Priya Nandakumar answers every enquiry with what will be growing on your date and a first estimate. We take twenty-four weddings a year, so earlier is kinder.</p></article>
          <article><h3>Workshops</h3><p>Jules Okafor keeps the seat list. Private tables for teams of six to twelve run on Monday evenings, when the studio is full of the morning's cut.</p></article>
          <article><h3>Farms and press</h3><p>Growers who want to join the fourteen, and anyone writing about seasonal flowers, reach Ines Calloway and Theo Marchetti. Theo replies from the van, so be patient.</p></article>
        </div>
      </div>
    </section>

    <section class="section band-delph cta" aria-labelledby="cta-title">
      <div class="wrap cta__in">
        <div>
          <h2 id="cta-title">Rather just <em>see the flowers?</em></h2>
          <p>Read this week's market report, then pick a size. Your first box arrives on Wednesday.</p>
          <div class="btn-row">
            <a class="btn btn--pollen" href="/pricing/">See subscriptions <span class="arrow" aria-hidden="true">&rarr;</span></a>
            <a class="btn btn--ghost-light" href="/#season">This week's stems</a>
          </div>
        </div>
        <img class="cta__art" src="/assets/img/dahlia.svg" alt="" width="220" height="330">
      </div>
    </section>
  </main>
</template>
