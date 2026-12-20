<script setup>
import { blogPage } from '~/utils/posts';

const props = defineProps({ number: { type: Number, required: true } });
const list = blogPage(props.number);
if (!list) throw createError({ statusCode: 404, statusMessage: 'Not found', fatal: true });
useHead({
  title: 'The journal: notes from Anther Flower Studio',
  meta: [
    { name: 'description', content: 'Notes from the cutting room at Anther in Kensington, Philadelphia: the Monday farm run, flower care, foam-free mechanics, weddings in a frost, and what is coming into season.' },
  ],
});
</script>

<template>
<main id="main">
    <section class="pagehead wrap" aria-labelledby="page-title">
      <div class="runhead"><span>Anther Weekly, No. 39</span><span>The journal</span><span>p. 26</span></div>
      <div class="pagehead__grid">
        <div>
          <p class="kicker">The journal</p>
          <h1 id="page-title">Notes from the <em>cutting room.</em></h1>
        </div>
        <p class="lede">The longer reads behind the market report: the Monday farm run, how to keep a stem alive, what we use instead of foam, and what the weather is doing to next month's flowers.</p>
      </div>
    </section>

    <section class="section section--flush" aria-labelledby="posts-title">
      <div class="wrap">
        <h2 class="visually-hidden" id="posts-title">Latest posts</h2>
        <div class="posts">
          <template v-for="entry in list.posts" :key="entry.url">
            <article class="post-card">
              <figure class="post-card__photo"><img :src="entry.cover" :alt="entry.alt" width="400" height="500" loading="lazy"></figure>
              <p class="post-card__meta"><span class="post-card__dept">From the cutting room</span><span>{{ entry.date }}</span></p>
              <h3 class="post-card__title"><a :href="entry.url">{{ entry.title }}</a></h3>
              <p class="post-card__excerpt">{{ entry.description }}</p>
            </article>
          </template>
        </div>

        <nav class="pagination" aria-label="Blog pages">
          <template v-if="list.prev"><a class="pagination__edge" :href="list.prev"><span aria-hidden="true">&larr;</span> Newer notes</a></template>
          <template v-if="list.next"><a class="pagination__edge pagination__edge--older" :href="list.next">Older notes <span aria-hidden="true">&rarr;</span></a></template>
        </nav>
      </div>
    </section>

    <section class="section band-delph cta" aria-labelledby="cta-title">
      <div class="wrap cta__in">
        <div>
          <h2 id="cta-title">The flowers in these notes <em>arrive Wednesday.</em></h2>
          <p>Subscribe by Sunday night and the week's market report comes with your first box.</p>
          <div class="btn-row">
            <a class="btn btn--pollen" href="/pricing/">Start a subscription <span class="arrow" aria-hidden="true">&rarr;</span></a>
            <a class="btn btn--ghost-light" href="/contact/">Write to the studio</a>
          </div>
        </div>
        <img class="cta__art" src="/assets/img/dahlia.svg" alt="" width="220" height="330">
      </div>
    </section>
  </main>
</template>
