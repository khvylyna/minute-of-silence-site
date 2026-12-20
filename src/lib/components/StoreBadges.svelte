<script>
  import snapcraftIcon from '../icons/snapcraft.svg?raw';
  import microsoftStoreIcon from '../icons/microsoft-store.svg?raw';
  import { t } from '../i18n/index.js';

  const stores = [
    {
      id: 'microsoft-store',
      name: 'Microsoft Store',
      href: 'https://apps.microsoft.com/detail/9N6P3X0KDD5W',
      icon: microsoftStoreIcon
    },
    {
      id: 'snapcraft',
      name: 'Snap Store',
      href: 'https://snapcraft.io/minute-of-silence',
      icon: snapcraftIcon
    }
  ];
</script>

<p class="store-badges__title">{$t.download.stores.title}</p>
<ul class="store-badges">
  {#each stores as store (store.id)}
    <li>
      <a
        class="store-badge"
        href={store.href}
        aria-label={$t.download.stores.openIn.replace('{store}', store.name)}
        target="_blank"
        rel="noopener noreferrer"
      >
        <span class="store-badge__icon" aria-hidden="true">{@html store.icon}</span>
        <span class="store-badge__name">{store.name}</span>
      </a>
    </li>
  {/each}
</ul>

<style>
  .store-badges__title {
    margin: 0 0 0.75rem;
    font-size: 0.7rem;
    letter-spacing: 0.1em;
    text-transform: uppercase;
  }

  .store-badges {
    display: flex;
    flex-wrap: wrap;
    gap: 0.75rem;
    margin: 0;
    padding: 0;
    list-style: none;
  }

  .store-badge {
    display: inline-flex;
    align-items: center;
    gap: 0.6rem;
    padding: 0.6rem 1rem;
    border: 2px solid #000;
    font-size: 0.8rem;
    line-height: 1.2;
    letter-spacing: 0.1em;
    text-transform: uppercase;
    text-decoration: none;
    color: inherit;
  }

  .store-badge:focus-visible {
    outline: 3px solid #000;
    outline-offset: 3px;
  }

  .store-badge__icon {
    display: inline-flex;
    width: 1.5rem;
    height: 1.5rem;
    flex: 0 0 1.5rem;
  }

  .store-badge__icon :global(svg) {
    width: 100%;
    height: 100%;
  }

  .store-badge__name {
    font-weight: 700;
  }
</style>
