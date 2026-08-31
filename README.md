# Order Notes for Craft Commerce

Add internal notes to Craft Commerce orders. Team members can annotate orders directly from the control panel and optionally notify customers by email.

![Screenshot](resources/img/screenshot-plugin.png)

## Requirements

- Craft CMS 5.5+
- Craft Commerce 5.0+
- PHP 8.2+

## Installation

```bash
composer require superbig/craft-ordernotes
```

Then go to **Settings → Plugins** and install Order Notes.

## Upgrading from 2.x

Order Notes **5.0.0** requires Craft 5.5+, Commerce 5.0+, and PHP 8.2+. There are no plugin schema migrations beyond the existing `ordernotes` table (`schemaVersion` remains `2.0.0`).

1. Update your project to Craft 5.5+ / Commerce 5 / PHP 8.2+.
2. `composer require superbig/craft-ordernotes:^5.0` (or update the constraint and run `composer update`).
3. Run Craft’s migrations / apply project config as usual for the CMS upgrade.
4. Confirm the plugin is enabled under **Settings → Plugins**.

## Quick Start

Once installed, a notes panel appears on the **Order History** tab of every Commerce order edit screen. Type a message, optionally check "Notify customer", and submit.

## Using Order Notes in Templates

Access order notes in Twig via the `craft.orderNotes` variable.

### Get notes by Order object

```twig
{% set order = craft.commerce.orders.number(orderNumber).one() %}
{% set notes = craft.orderNotes.getNotesForOrder(order) %}

{% if notes %}
    <h3>Order Notes</h3>
    {% for note in notes %}
        <div class="note">
            <strong>{{ note.getUsername() }}</strong>
            <time>{{ note.dateCreated|date('Y-m-d H:i') }}</time>
            <p>{{ note.message|nl2br }}</p>
        </div>
    {% endfor %}
{% endif %}
```

### Get notes by order ID

```twig
{% set notes = craft.orderNotes.getNotesByOrderId(order.id) %}
```

### Available properties

| Property | Type | Description |
|----------|------|-------------|
| `note.id` | `int` | Note ID |
| `note.message` | `string` | Note content |
| `note.orderId` | `int` | Associated order ID |
| `note.userId` | `int` | Author's user ID |
| `note.notify` | `bool` | Whether the customer was notified |
| `note.dateCreated` | `DateTime` | When the note was created |
| `note.dateUpdated` | `DateTime` | When the note was last updated |
| `note.getUser()` | `User` | The User element who created the note |
| `note.getUsername()` | `string` | Username of the note author |

## Configuration

Configure via the CP settings page or a `config/order-notes.php` file:

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `notifyEmailFrom` | `string` | `''` | Sender email address (falls back to system email) |
| `notifyEmailFromName` | `string` | `''` | Sender name (falls back to system name) |
| `notifyEmailTemplate` | `string` | `''` | Path to HTML email template |
| `notifyEmailTemplateText` | `string` | `''` | Path to plain text email template |
| `notifyEmailSubject` | `string` | `''` | Email subject (Twig, receives `order` and `note`) |

### Config file example

```php
<?php

return [
    'notifyEmailFrom' => '',
    'notifyEmailFromName' => '',
    'notifyEmailTemplate' => '_emails/order-note',
    'notifyEmailTemplateText' => '_emails/order-note-text',
    'notifyEmailSubject' => 'Update on your order {{ order.reference }}',
];
```

Email templates receive `order` (Commerce Order) and `note` (OrderNotesModel) as variables. See `sample-email/_email.twig` for a starting point.

## Support

- [GitHub Issues](https://github.com/sjelfull/craft-ordernotes/issues)
- [Changelog](https://github.com/sjelfull/craft-ordernotes/blob/master/CHANGELOG.md)

Brought to you by [Superbig](https://superbig.co)
