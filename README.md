import { render } from 'preact';
import { useState } from 'preact/hooks';

interface Money {
  amount: string;
  currencyCode: string;
}

interface LineItemImage {
  url: string;
  altText: string | null;
}

interface LineItem {
  id: string;
  title: string;
  variantTitle: string | null;
  quantity: number;
  originalUnitPriceSet: { shopMoney: Money };
  image: LineItemImage | null;
}

interface OrderCustomer {
  firstName: string | null;
  lastName: string | null;
}

interface MailingAddress {
  firstName: string | null;
  lastName: string | null;
  address1: string | null;
  address2: string | null;
  city: string | null;
  province: string | null;
  zip: string | null;
  country: string | null;
}

interface OrderSummary {
  id: string;
  name: string;
  customer: OrderCustomer | null;
}

interface OrderDetail extends OrderSummary {
  lineItems: LineItem[];
  hasMoreLineItems: boolean;
  createdAt: string;
  shippingAddress: MailingAddress | null;
  billingAddress: MailingAddress | null;
}

function applySavedSequence(items: LineItem[], savedIds: string[]): LineItem[] {
  const byId: Map<string, LineItem> = new Map();
  items.forEach((item) => byId.set(item.id, item));
  const ordered: LineItem[] = [];
  const used: Set<string> = new Set();
  savedIds.forEach((id) => {
    const match = byId.get(id);
    if (match && !used.has(id)) {
      ordered.push(match);
      used.add(id);
    }
  });
  items.forEach((item) => {
    if (!used.has(item.id)) {
      ordered.push(item);
    }
  });
  return ordered;
}

function parseSavedIds(raw: string | null | undefined): string[] | null {
  if (!raw) return null;
  try {
    const parsed: unknown = JSON.parse(raw);
    if (!Array.isArray(parsed)) return null;
    const ids: string[] = [];
    for (const entry of parsed) {
      if (typeof entry !== 'string') return null;
      ids.push(entry);
    }
    return ids;
  } catch {
    return null;
  }
}

function formatMoney(amount: number, currencyCode: string): string {
  try {
    return new Intl.NumberFormat(undefined, {
      style: 'currency',
      currency: currencyCode,
    }).format(amount);
  } catch {
    return `${amount.toFixed(2)} ${currencyCode}`;
  }
}

function customerName(customer: OrderCustomer | null): string {
  if (!customer) return 'No customer';
  const parts: string[] = [];
  if (customer.firstName) parts.push(customer.firstName);
  if (customer.lastName) parts.push(customer.lastName);
  return parts.length > 0 ? parts.join(' ') : 'No customer';
}

function showVariant(variantTitle: string | null): boolean {
  if (!variantTitle) return false;
  if (variantTitle === 'Default Title') return false;
  return true;
}

function formatOrderDate(iso: string | null | undefined): string {
  if (!iso) return '';
  const date: Date = new Date(iso);
  if (Number.isNaN(date.getTime())) return '';
  try {
    return new Intl.DateTimeFormat(undefined, {
      year: 'numeric',
      month: 'long',
      day: 'numeric',
    }).format(date);
  } catch {
    return date.toDateString();
  }
}

function addressLines(address: MailingAddress | null): string[] {
  if (!address) return [];
  const lines: string[] = [];
  const nameParts: string[] = [];
  if (address.firstName) nameParts.push(address.firstName);
  if (address.lastName) nameParts.push(address.lastName);
  if (nameParts.length > 0) lines.push(nameParts.join(' '));
  if (address.address1) lines.push(address.address1);
  if (address.address2) lines.push(address.address2);
  const cityParts: string[] = [];
  if (address.city) cityParts.push(address.city);
  const regionZip: string[] = [];
  if (address.province) regionZip.push(address.province);
  if (address.zip) regionZip.push(address.zip);
  const regionZipJoined: string = regionZip.join(' ').trim();
  if (cityParts.length > 0 && regionZipJoined.length > 0) {
    lines.push(`${cityParts.join(', ')}, ${regionZipJoined}`);
  } else if (cityParts.length > 0) {
    lines.push(cityParts.join(', '));
  } else if (regionZipJoined.length > 0) {
    lines.push(regionZipJoined);
  }
  if (address.country) lines.push(address.country);
  return lines;
}

const SEARCH_ORDERS_QUERY = `query SearchOrders($query: String!) {
  orders(first: 20, query: $query) {
    edges {
      node {
        id
        name
        customer {
          firstName
          lastName
        }
      }
    }
  }
}`;

const GET_ORDER_QUERY = `query GetOrderDetails($id: ID!) {
  order(id: $id) {
    id
    name
    createdAt
    customer {
      firstName
      lastName
    }
    shippingAddress {
      firstName
      lastName
      address1
      address2
      city
      province
      zip
      country
    }
    billingAddress {
      firstName
      lastName
      address1
      address2
      city
      province
      zip
      country
    }
    lineItemOrder: metafield(namespace: "custom", key: "line_item_order") {
      id
      value
    }
    lineItems(first: 100) {
      edges {
        node {
          id
          title
          variantTitle
          quantity
          originalUnitPriceSet {
            shopMoney {
              amount
              currencyCode
            }
          }
          image {
            url
            altText
          }
        }
      }
      pageInfo {
        hasNextPage
      }
    }
  }
}`;

const SAVE_ORDER_METAFIELD_MUTATION = `mutation SaveLineItemOrder($metafields: [MetafieldsSetInput!]!) {
  metafieldsSet(metafields: $metafields) {
    metafields {
      id
      value
    }
    userErrors {
      field
      message
      code
    }
  }
}`;

function Extension() {
  const [searchValue, setSearchValue] = useState<string>('');
  const [searching, setSearching] = useState<boolean>(false);
  const [searchError, setSearchError] = useState<string | null>(null);
  const [searchResults, setSearchResults] = useState<OrderSummary[] | null>(null);
  const [lastSearchTerm, setLastSearchTerm] = useState<string>('');

  const [loadingOrder, setLoadingOrder] = useState<boolean>(false);
  const [orderError, setOrderError] = useState<string | null>(null);
  const [order, setOrder] = useState<OrderDetail | null>(null);
  const [originalLineItems, setOriginalLineItems] = useState<LineItem[]>([]);
  const [lineItems, setLineItems] = useState<LineItem[]>([]);
  const [restoredFromSaved, setRestoredFromSaved] = useState<boolean>(false);

  const [saving, setSaving] = useState<boolean>(false);
  const [saveError, setSaveError] = useState<string | null>(null);
  const [justSaved, setJustSaved] = useState<boolean>(false);

  const trimmedSearch: string = searchValue.trim();
  const canSearch: boolean = trimmedSearch.length > 0 && !searching;

  async function runSearch(): Promise<void> {
    if (trimmedSearch.length === 0) return;
    setSearching(true);
    setSearchError(null);
    setSearchResults(null);

    const cleaned: string = trimmedSearch.replace(/^#/, '');
    const queryString: string = `name:${cleaned}`;

    try {
      const { data, errors } = await shopify.query(SEARCH_ORDERS_QUERY, {
        variables: { query: queryString },
      });

      if (errors && errors.length > 0) {
        setSearchError(errors.map((e: { message: string }) => e.message).join(', '));
        setSearching(false);
        return;
      }

      const edges = data?.orders?.edges ?? [];
      const results: OrderSummary[] = edges.map((edge: { node: OrderSummary }) => edge.node);
      setSearchResults(results);
      setLastSearchTerm(trimmedSearch);
    } catch (err) {
      const message: string = err instanceof Error ? err.message : 'Failed to search orders.';
      setSearchError(message);
    } finally {
      setSearching(false);
    }
  }

  async function selectOrder(orderId: string): Promise<void> {
    setLoadingOrder(true);
    setOrderError(null);

    try {
      const { data, errors } = await shopify.query(GET_ORDER_QUERY, {
        variables: { id: orderId },
      });

      if (errors && errors.length > 0) {
        setOrderError(errors.map((e: { message: string }) => e.message).join(', '));
        setLoadingOrder(false);
        return;
      }

      const fetched = data?.order;
      if (!fetched) {
        setOrderError('Order could not be loaded.');
        setOrder(null);
        setOriginalLineItems([]);
        setLineItems([]);
        setLoadingOrder(false);
        return;
      }

      const items: LineItem[] = (fetched.lineItems?.edges ?? []).map(
        (edge: { node: LineItem }) => edge.node,
      );
      const hasMore: boolean = Boolean(fetched.lineItems?.pageInfo?.hasNextPage);

      const savedRaw: string | null | undefined = fetched.lineItemOrder?.value;
      const savedIds: string[] | null = parseSavedIds(savedRaw);
      const initialItems: LineItem[] =
        savedIds && savedIds.length > 0 ? applySavedSequence(items, savedIds) : items;
      const didRestore: boolean = savedIds !== null && savedIds.length > 0;

      const detail: OrderDetail = {
        id: fetched.id,
        name: fetched.name,
        customer: fetched.customer,
        lineItems: initialItems,
        hasMoreLineItems: hasMore,
        createdAt: typeof fetched.createdAt === 'string' ? fetched.createdAt : '',
        shippingAddress: fetched.shippingAddress ?? null,
        billingAddress: fetched.billingAddress ?? null,
      };

      setOrder(detail);
      setOriginalLineItems(initialItems);
      setLineItems(initialItems);
      setRestoredFromSaved(didRestore);
      setSaveError(null);
      setJustSaved(false);
    } catch (err) {
      const message: string = err instanceof Error ? err.message : 'Failed to load the order.';
      setOrderError(message);
    } finally {
      setLoadingOrder(false);
    }
  }

  function moveUp(index: number): void {
    if (index <= 0) return;
    setLineItems((current) => {
      const next: LineItem[] = current.slice();
      const tmp: LineItem = next[index - 1];
      next[index - 1] = next[index];
      next[index] = tmp;
      return next;
    });
  }

  function moveDown(index: number): void {
    setLineItems((current) => {
      if (index >= current.length - 1) return current;
      const next: LineItem[] = current.slice();
      const tmp: LineItem = next[index + 1];
      next[index + 1] = next[index];
      next[index] = tmp;
      return next;
    });
  }

  function resetOrder(): void {
    setLineItems(originalLineItems);
  }

  async function saveOrder(): Promise<void> {
    if (!order || lineItems.length === 0) return;
    setSaving(true);
    setSaveError(null);
    setJustSaved(false);

    const ids: string[] = lineItems.map((item) => item.id);
    const value: string = JSON.stringify(ids);

    try {
      const { data, errors } = await shopify.query(SAVE_ORDER_METAFIELD_MUTATION, {
        variables: {
          metafields: [
            {
              ownerId: order.id,
              namespace: 'custom',
              key: 'line_item_order',
              type: 'json',
              value,
            },
          ],
        },
      });

      if (errors && errors.length > 0) {
        setSaveError(errors.map((e: { message: string }) => e.message).join(', '));
        return;
      }

      const userErrors = data?.metafieldsSet?.userErrors ?? [];
      if (userErrors.length > 0) {
        const message: string = userErrors
          .map((e: { field: string[] | null; message: string }) =>
            e.field ? `${e.field.join('.')}: ${e.message}` : e.message,
          )
          .join(', ');
        setSaveError(message);
        return;
      }

      setOriginalLineItems(lineItems);
      setRestoredFromSaved(true);
      setJustSaved(true);
      setTimeout(() => setJustSaved(false), 2000);
    } catch (err) {
      const message: string = err instanceof Error ? err.message : 'Failed to save the sequence.';
      setSaveError(message);
    } finally {
      setSaving(false);
    }
  }

  const hasOrder: boolean = order !== null;
  const hasLineItems: boolean = lineItems.length > 0;

  const printTotal: number = lineItems.reduce((sum, item) => {
    const unit: number = parseFloat(item.originalUnitPriceSet.shopMoney.amount);
    return sum + unit * item.quantity;
  }, 0);
  const printCurrency: string =
    lineItems.length > 0 ? lineItems[0].originalUnitPriceSet.shopMoney.currencyCode : 'USD';

  return (
    <>
      <s-page heading="Line Item Reorder">
        <s-section id="search-section">
          <s-heading>Find an order</s-heading>
          <s-paragraph>
            Search by order number (for example, 1001 or #1001) to load its line items.
          </s-paragraph>
          <s-stack direction="inline" gap="base" alignItems="end">
            <s-search-field
              label="Order number"
              placeholder="e.g. 1001"
              value={searchValue}
              onInput={(event: Event) => {
                const target = event.target as HTMLInputElement;
                setSearchValue(target.value);
              }}
              onChange={(event: Event) => {
                const target = event.target as HTMLInputElement;
                setSearchValue(target.value);
              }}
            />
            <s-button
              variant="primary"
              disabled={!canSearch}
              loading={searching}
              onClick={runSearch}
            >
              Search
            </s-button>
          </s-stack>

          {searchError ? (
            <s-banner tone="critical" heading="Search failed">
              <s-text>{searchError}</s-text>
            </s-banner>
          ) : null}

          {searchResults !== null && !searchError ? (
            searchResults.length === 0 ? (
              <s-paragraph color="subdued">
                No orders found matching '{lastSearchTerm}'.
              </s-paragraph>
            ) : (
              <s-table variant="auto">
                <s-table-header-row>
                  <s-table-header listSlot="primary">Order</s-table-header>
                  <s-table-header listSlot="secondary">Customer</s-table-header>
                  <s-table-header>Action</s-table-header>
                </s-table-header-row>
                <s-table-body>
                  {searchResults.map((result) => (
                    <s-table-row key={result.id}>
                      <s-table-cell>
                        <s-text type="strong">{result.name}</s-text>
                      </s-table-cell>
                      <s-table-cell>{customerName(result.customer)}</s-table-cell>
                      <s-table-cell>
                        <s-button onClick={() => selectOrder(result.id)} disabled={loadingOrder}>
                          Select
                        </s-button>
                      </s-table-cell>
                    </s-table-row>
                  ))}
                </s-table-body>
              </s-table>
            )
          ) : null}
        </s-section>

        <s-section id="line-items-section">
          <s-heading>{hasOrder ? `Line items for ${order!.name}` : 'Line items'}</s-heading>

          {orderError ? (
            <s-banner tone="critical" heading="Could not load order">
              <s-text>{orderError}</s-text>
            </s-banner>
          ) : null}

          {loadingOrder ? (
            <s-stack direction="inline" gap="base" alignItems="center">
              <s-spinner />
              <s-text>Loading order…</s-text>
            </s-stack>
          ) : null}

          {!loadingOrder && !hasOrder && !orderError ? (
            <s-paragraph color="subdued">
              Search for an order above to view and reorder its line items.
            </s-paragraph>
          ) : null}

          {!loadingOrder && hasOrder ? (
            <s-stack direction="block" gap="base">
              <s-paragraph>
                <s-text type="strong">Customer: </s-text>
                {customerName(order!.customer)}
              </s-paragraph>

              {order!.hasMoreLineItems ? (
                <s-banner tone="info">
                  <s-text>Only the first 100 line items of this order are shown.</s-text>
                </s-banner>
              ) : null}

              {restoredFromSaved ? (
                <s-banner tone="info">
                  <s-text>Custom order restored from saved sequence.</s-text>
                </s-banner>
              ) : null}

              {saveError ? (
                <s-banner tone="critical" heading="Could not save order">
                  <s-text>{saveError}</s-text>
                </s-banner>
              ) : null}

              {!hasLineItems ? (
                <s-paragraph color="subdued">This order has no line items.</s-paragraph>
              ) : (
                <s-stack direction="block" gap="small">
                  {lineItems.map((item, index) => {
                    const unitAmount: number = parseFloat(
                      item.originalUnitPriceSet.shopMoney.amount,
                    );
                    const currency: string = item.originalUnitPriceSet.shopMoney.currencyCode;
                    const lineTotal: number = unitAmount * item.quantity;
                    const isFirst: boolean = index === 0;
                    const isLast: boolean = index === lineItems.length - 1;
                    return (
                      <s-box
                        key={item.id}
                        padding="base"
                        borderWidth="base"
                        borderColor="subdued"
                        borderRadius="base"
                      >
                        <s-stack direction="inline" gap="base" alignItems="center">
                          <s-text type="strong">{index + 1}.</s-text>
                          {item.image ? (
                            <s-thumbnail
                              src={item.image.url}
                              alt={item.image.altText ?? item.title}
                              size="small"
                            />
                          ) : (
                            <s-box padding="large" background="subdued" borderRadius="base" />
                          )}
                          <s-stack direction="block" gap="small-100">
                            <s-text type="strong">{item.title}</s-text>
                            {showVariant(item.variantTitle) ? (
                              <s-text color="subdued">{item.variantTitle}</s-text>
                            ) : null}
                            <s-text color="subdued">
                              Qty {item.quantity} · {formatMoney(unitAmount, currency)} each · Total{' '}
                              {formatMoney(lineTotal, currency)}
                            </s-text>
                          </s-stack>
                          <s-stack direction="inline" gap="small">
                            <s-button
                              disabled={isFirst}
                              onClick={() => moveUp(index)}
                              accessibilityLabel={`Move ${item.title} up`}
                            >
                              ↑
                            </s-button>
                            <s-button
                              disabled={isLast}
                              onClick={() => moveDown(index)}
                              accessibilityLabel={`Move ${item.title} down`}
                            >
                              ↓
                            </s-button>
                          </s-stack>
                        </s-stack>
                      </s-box>
                    );
                  })}
                </s-stack>
              )}

              <s-stack direction="inline" gap="base" alignItems="center">
                <s-button
                  variant="primary"
                  onClick={saveOrder}
                  loading={saving}
                  disabled={!hasLineItems || saving}
                >
                  {saving ? 'Saving…' : justSaved ? 'Saved ✓' : 'Save order'}
                </s-button>
                <s-button commandFor="print-view-modal" command="--show" disabled={!hasLineItems}>
                  Order view
                </s-button>
                <s-button onClick={resetOrder} disabled={!hasLineItems}>
                  Reset order
                </s-button>
              </s-stack>
            </s-stack>
          ) : null}
        </s-section>
      </s-page>

      <s-modal
        id="print-view-modal"
        heading={hasOrder ? `Order view — ${order!.name}` : 'Order view'}
        size="large"
      >
        {hasOrder ? (
          <s-stack direction="block" gap="base">
            <s-stack direction="block" gap="small-100">
              <s-heading>Order {order!.name}</s-heading>
              {order!.createdAt ? (
                <s-text color="subdued">{formatOrderDate(order!.createdAt)}</s-text>
              ) : null}
            </s-stack>

            <s-divider />

            <s-stack direction="inline" gap="base">
              <s-box padding="base" borderWidth="base" borderColor="subdued" borderRadius="base">
                <s-stack direction="block" gap="small">
                  <s-text type="strong">Ship to</s-text>
                  {addressLines(order!.shippingAddress).length === 0 ? (
                    <s-text color="subdued">No shipping address</s-text>
                  ) : (
                    <s-stack direction="block" gap="small-100">
                      {addressLines(order!.shippingAddress).map((line, idx) => (
                        <s-text key={`ship-${idx}`}>{line}</s-text>
                      ))}
                    </s-stack>
                  )}
                </s-stack>
              </s-box>
              <s-box padding="base" borderWidth="base" borderColor="subdued" borderRadius="base">
                <s-stack direction="block" gap="small">
                  <s-text type="strong">Bill to</s-text>
                  {addressLines(order!.billingAddress).length === 0 ? (
                    <s-text color="subdued">No billing address</s-text>
                  ) : (
                    <s-stack direction="block" gap="small-100">
                      {addressLines(order!.billingAddress).map((line, idx) => (
                        <s-text key={`bill-${idx}`}>{line}</s-text>
                      ))}
                    </s-stack>
                  )}
                </s-stack>
              </s-box>
            </s-stack>

            <s-divider />

            <s-table variant="auto">
              <s-table-header-row>
                <s-table-header>#</s-table-header>
                <s-table-header listSlot="primary">Item</s-table-header>
                <s-table-header format="numeric">Qty</s-table-header>
                <s-table-header format="currency">Unit price</s-table-header>
                <s-table-header format="currency">Line total</s-table-header>
              </s-table-header-row>
              <s-table-body>
                {lineItems.map((item, index) => {
                  const unitAmount: number = parseFloat(item.originalUnitPriceSet.shopMoney.amount);
                  const currency: string = item.originalUnitPriceSet.shopMoney.currencyCode;
                  const lineTotal: number = unitAmount * item.quantity;
                  return (
                    <s-table-row key={item.id}>
                      <s-table-cell>{index + 1}</s-table-cell>
                      <s-table-cell>
                        <s-stack direction="inline" gap="base" alignItems="center">
                          {item.image ? (
                            <s-thumbnail
                              src={item.image.url}
                              alt={item.image.altText ?? item.title}
                              size="small"
                            />
                          ) : (
                            <s-box padding="large" background="subdued" borderRadius="base" />
                          )}
                          <s-stack direction="block" gap="small-100">
                            <s-text type="strong">{item.title}</s-text>
                            {showVariant(item.variantTitle) ? (
                              <s-text color="subdued">{item.variantTitle}</s-text>
                            ) : null}
                          </s-stack>
                        </s-stack>
                      </s-table-cell>
                      <s-table-cell>{item.quantity}</s-table-cell>
                      <s-table-cell>{formatMoney(unitAmount, currency)}</s-table-cell>
                      <s-table-cell>{formatMoney(lineTotal, currency)}</s-table-cell>
                    </s-table-row>
                  );
                })}
                <s-table-row>
                  <s-table-cell />
                  <s-table-cell>
                    <s-text type="strong">Total</s-text>
                  </s-table-cell>
                  <s-table-cell />
                  <s-table-cell />
                  <s-table-cell>
                    <s-text type="strong">{formatMoney(printTotal, printCurrency)}</s-text>
                  </s-table-cell>
                </s-table-row>
              </s-table-body>
            </s-table>

            <s-paragraph color="subdued">
              Tip: use your browser's print shortcut (Cmd/Ctrl + P) to send this view to a printer.
              This view does not modify the actual Shopify order.
            </s-paragraph>
          </s-stack>
        ) : (
          <s-paragraph>No order selected.</s-paragraph>
        )}

        <s-button slot="secondary-actions" commandFor="print-view-modal" command="--hide">
          Close
        </s-button>
      </s-modal>
    </>
  );
}

export default (): void => render(<Extension />, document.body);
