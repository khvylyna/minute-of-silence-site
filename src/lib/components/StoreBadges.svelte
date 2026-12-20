<script>
  import snapcraftIcon from '../icons/snapcraft.svg?raw';
  import microsoftStoreIcon from '../icons/microsoft-store.svg?raw';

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

<ul class="store-badges">
  {#each stores as store (store.id)}
    <li>
      <a
        class="store-badge btn btn--ghost"
        href={store.href}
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
  .store-badges {
    display: flex;
    flex-wrap: wrap;
    gap: 0.75rem;
    margin: 0;
    padding: 0;
    list-style: none;
  }

  .store-badge {
    gap: 0.6rem;
    padding: 0.6rem 1rem;
    text-decoration: none;
    color: inherit;
  }

  .store-badge:hover,
  .store-badge:focus-visible {
    background: #000;
    color: #fff;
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
