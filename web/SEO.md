# Search and sharing

For public pages, agree on the production origin, indexable routes and languages. Keep internal dashboards, account pages, preview links and staging out of search results. Enforce [access controls](../backend/AUTH.md) separately for private data.

- Set shared defaults in the layout. Use static `metadata` for fixed pages and `generateMetadata` for record-specific titles, descriptions and preview images. Use the configured production origin for canonical URLs. [Next.js metadata](https://nextjs.org/docs/app/getting-started/metadata-and-og-images)
- For [localized routes](I18N.md), publish a canonical per language and point language alternates at equivalent pages. Decide which filtered or paginated results deserve independent URLs. Remove tracking parameters from canonical links. [Canonical and language alternates](https://nextjs.org/docs/app/api-reference/functions/generate-metadata)
- Build the [sitemap](https://nextjs.org/docs/app/api-reference/file-conventions/metadata/sitemap) from published, indexable routes. Apply `noindex` to nonpublic previews and exclude staging URLs from the sitemap.

**Verify** the rendered title, canonical URL, index directives and social preview on one public detail page. Compare staging and production outputs, including the sitemap.
