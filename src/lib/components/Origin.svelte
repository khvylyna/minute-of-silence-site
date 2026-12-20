<script>
  import { t } from '../i18n/index.js';
</script>

<section id="origin" class="section">
  <div class="container">
    <header class="section__header">
      <div class="section__eyebrow">{$t.origin.eyebrow}</div>
      <h2 class="section__title section__title--compact">{$t.origin.title}</h2>
      <p class="section__description">{$t.origin.description}</p>
    </header>

    <div class="grid grid-2 gap-4 items-start">
      <div class="flex flex-col gap-4">
        <div class="profile-card">
          <div class="profile-card__avatar">
            <img src="/images/bohdan-hdal.jpg" alt={$t.origin.authorName} width="256" height="256" loading="lazy">
          </div>
          <div class="profile-card__meta">
            <div class="profile-card__name">{$t.origin.authorName}</div>
            <div class="profile-card__role">{$t.origin.authorLabel}</div>
          </div>
        </div>
        <div class="info-block">
          <div class="info-block__title">{$t.origin.authorQuote}</div>
          <div class="info-item">
            <div class="info-item__value">{$t.origin.authorContent}</div>
          </div>
          <a href="https://bohdan.com.ua/memoryminute"
             class="btn btn--ghost underline hover:underline-wavy"
             target="_blank">
            {$t.origin.authorLink}
          </a>
        </div>
      </div>

      <div class="card card--thick">
        <p class="text-lg font-bold leading-snug mb-4">{$t.origin.quote}</p>
        <p class="card__meta">{$t.origin.quoteAuthor}</p>
      </div>
    </div>
  </div>
</section>