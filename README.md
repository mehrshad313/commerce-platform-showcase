# Commerce Platform

A white label e-commerce platform with a storefront, admin dashboard and backend API.

## Features
- Product catalog and storefront
- Inventory and order management
- Tenant-aware backend modules
- Shared UI components and API clients

## Tech Stack
Next.js, React, TypeScript, NestJS, Prisma, PostgreSQL, Tailwind CSS, Docker
## Technology in Action

### NestJS — Product REST API

Excerpt from the product controller.

```typescript
@Controller({ path: 'catalog', version: '1' })
export class ProductsController {
  constructor(
    private readonly productsService: ProductsService,
  ) {}

  @Get('products/:productId')
  @PermissionsRequired(PERMISSION_CODES.CATALOG_PRODUCTS_READ)
  getProduct(
    @Param('productId', ParseUUIDPipe) productId: string,
  ) {
    return this.productsService.getProduct(productId);
  }
}
```

### Next.js & React — Storefront

The storefront uses Next.js routing and React components to display products.

```tsx
import Link from 'next/link';

export function ProductLink({
  slug,
  title,
  locale,
}: {
  slug: string;
  title: string;
  locale: string;
}) {
  return (
    <Link href={`/${locale}/products/${encodeURIComponent(slug)}`}>
      {title}
    </Link>
  );
}
```

### Stack Overview
- Next.js / React — Storefront and admin interface
- NestJS — REST API and domain modules
- Prisma / PostgreSQL — Data access and persistence
- Tailwind CSS — Interface styling
- Docker — Containerized services

The React example is a simplified adaptation of the storefront component.

## Source Code
The full application is maintained in a private repository. Architecture and implementation can be discussed during an interview.
