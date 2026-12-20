<script>
  import snapcraftIcon from '../icons/snapcraft.svg?raw';
  import microsoftStoreIcon from '../icons/microsoft-store.svg?raw';
  import { t } from '../i18n/index.js';

  const withClasses = (svg) => svg.replace('<svg', '<svg class="w-6 h-6" aria-hidden="true"');

  const stores = [
    {
      id: 'microsoft-store',
      name: 'Microsoft Store',
      href: 'https://apps.microsoft.com/detail/9N6P3X0KDD5W',
      icon: withClasses(microsoftStoreIcon)
    },
    {
      id: 'snapcraft',
      name: 'Snap Store',
      href: 'https://snapcraft.io/minute-of-silence',
      icon: withClasses(snapcraftIcon)
    }
  ];
</script>

<p class="text-xs uppercase tracking-wider mb-3">{$t.download.stores.title}</p>
<div class="flex flex-wrap gap-3">
  {#each stores as store (store.id)}
    <a
      class="inline-flex items-center gap-3 px-4 py-2 border-2 border-solid border-black text-left uppercase tracking-wider leading-tight no-underline"
      style="min-width: 12rem"
      href={store.href}
      aria-label={$t.download.stores.openIn.replace('{store}', store.name)}
      target="_blank"
      rel="noopener noreferrer"
    >
      {@html store.icon}
      <span>
        <span class="block text-xs font-normal mb-1">{$t.download.stores.getItFrom}</span>
        <span class="block text-sm font-bold">{store.name}</span>
      </span>
    </a>
  {/each}
</div>
