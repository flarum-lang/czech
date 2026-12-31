# Český jazykový balíček pro [Flarum](https://flarum.org/)

[![Latest Stable Version](https://img.shields.io/packagist/v/flarum-lang/czech?color=success&label=stable)](https://packagist.org/packages/flarum-lang/czech)
[![License](https://img.shields.io/packagist/l/flarum-lang/czech)](https://packagist.org/packages/flarum-lang/czech)
[![Total Downloads](https://img.shields.io/packagist/dt/flarum-lang/czech)](https://packagist.org/packages/flarum-lang/czech/stats)
[![Monthly Downloads](https://img.shields.io/packagist/dm/flarum-lang/czech)](https://packagist.org/packages/flarum-lang/czech/stats)

České překlady pro Flarum a oblíbená rozšíření ([úplný seznam](#stav-překladů)). Vyžaduje Flarum <!-- flarum-version-start -->`2.0.0`<!-- flarum-version-stop --> nebo novější.

[Read in English](https://github.com/flarum-lang/czech/blob/2.x/README.md)

<!-- flarum-lines-start -->

Prohlížíte si jazykový balíček pro **Flarum 2.x**. Jakou verzi používá vaše fórum, zjistíte na nástěnce v administraci.

Používá vaše fórum Flarum 1.x? [Přejít na jazykový balíček pro Flarum 1.x](https://github.com/flarum-lang/czech/tree/master).

<!-- flarum-lines-stop -->


## Překládání

**[Překládat do češtiny na Weblate](https://weblate.rob006.net/languages/cs/flarum2/)**

Překlady vznikají na Weblate, není potřeba umět programovat ani znát Git. Můžete také otevřít pull request v [rob006-software/flarum-translations](https://github.com/rob006-software/flarum-translations/tree/flarum2) (větev `flarum2`, adresář `translations/cs/`). Neupravujte soubory s překlady v tomto repozitáři: generují se automaticky a vaše změny by byly přepsány.


## Správci

<!-- maintainers-start -->

Správci tohoto jazykového balíčku: [@YelehaUwU](https://github.com/YelehaUwU). Nové verze vycházejí po schválení správcem, nebo automaticky asi po týdnu, pokud nikdo nezareaguje.

<!-- maintainers-stop -->


## Instalace

Pomocí [Composer](https://getcomposer.org/), v adresáři vašeho fóra:

<!-- install-command-start -->

```console
composer require "flarum-lang/czech:*"
```

<!-- install-command-stop -->

Pomocí [Extension Manager](https://github.com/flarum/extension-manager): najděte `flarum-lang/czech` v administraci a nainstalujte jej.

Poté jazykový balíček v administraci zapněte. Na stránce *Základní nastavení* (*Basics*) jej můžete nastavit jako výchozí jazyk.


## Aktualizace

```console
composer update flarum-lang/czech
php flarum cache:clear
```

Extension Manager vymaže mezipaměť sám.


## Nestabilní verze

Nestabilní verze obsahuje nejnovější překlady, dříve než jsou zkontrolovány a vydány. Nainstalujte ji pomocí Composeru:

<!-- unstable-command-start -->

```console
composer require "flarum-lang/czech:1.x-dev|2.x-dev"
php flarum cache:clear
```

<!-- unstable-command-stop -->

Pro návrat ke stabilním verzím spusťte příkaz z části [Instalace](#instalace) a vymažte mezipaměť.


## Problémy a návrhy

Hlaste je na [GitHubu](https://github.com/flarum-lang/czech/issues) nebo na [fóru](https://discuss.flarum.org/d/35138).


## Stav překladů

### Jádro Flarum

| Komponenta | Stav |
| --- | --- |
| [Core](https://github.com/flarum/flarum-core) | [![Stav překladu](https://weblate.rob006.net/widgets/flarum2/cs/core/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/core/cs/) |
| Validation | [![Stav překladu](https://weblate.rob006.net/widgets/flarum2/cs/validation/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/validation/cs/) |

### Oficiální rozšíření

<!-- flarum-extensions-list-start -->

| Rozšíření | Stav |
| --- | --- |
| [`flarum/akismet`](https://github.com/flarum/akismet) | [![Stav překladu](https://weblate.rob006.net/widgets/flarum2/cs/flarum-akismet/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-akismet/cs/) |
| [`flarum/approval`](https://github.com/flarum/approval) | [![Stav překladu](https://weblate.rob006.net/widgets/flarum2/cs/flarum-approval/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-approval/cs/) |
| [`flarum/bbcode`](https://github.com/flarum/bbcode) | [![Stav překladu](https://weblate.rob006.net/widgets/flarum2/cs/flarum-bbcode/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-bbcode/cs/) |
| [`flarum/emoji`](https://github.com/flarum/emoji) | [![Stav překladu](https://weblate.rob006.net/widgets/flarum2/cs/flarum-emoji/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-emoji/cs/) |
| [`flarum/extension-manager`](https://github.com/flarum/extension-manager) | [![Stav překladu](https://weblate.rob006.net/widgets/flarum2/cs/flarum-extension-manager/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-extension-manager/cs/) |
| [`flarum/flags`](https://github.com/flarum/flags) | [![Stav překladu](https://weblate.rob006.net/widgets/flarum2/cs/flarum-flags/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-flags/cs/) |
| [`flarum/gdpr`](https://github.com/flarum/gdpr) | [![Stav překladu](https://weblate.rob006.net/widgets/flarum2/cs/flarum-gdpr/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-gdpr/cs/) |
| [`flarum/likes`](https://github.com/flarum/likes) | [![Stav překladu](https://weblate.rob006.net/widgets/flarum2/cs/flarum-likes/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-likes/cs/) |
| [`flarum/lock`](https://github.com/flarum/lock) | [![Stav překladu](https://weblate.rob006.net/widgets/flarum2/cs/flarum-lock/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-lock/cs/) |
| [`flarum/markdown`](https://github.com/flarum/markdown) | [![Stav překladu](https://weblate.rob006.net/widgets/flarum2/cs/flarum-markdown/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-markdown/cs/) |
| [`flarum/mentions`](https://github.com/flarum/mentions) | [![Stav překladu](https://weblate.rob006.net/widgets/flarum2/cs/flarum-mentions/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-mentions/cs/) |
| [`flarum/nicknames`](https://github.com/flarum/nicknames) | [![Stav překladu](https://weblate.rob006.net/widgets/flarum2/cs/flarum-nicknames/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-nicknames/cs/) |
| [`flarum/pusher`](https://github.com/flarum/pusher) | [![Stav překladu](https://weblate.rob006.net/widgets/flarum2/cs/flarum-pusher/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-pusher/cs/) |
| [`flarum/statistics`](https://github.com/flarum/statistics) | [![Stav překladu](https://weblate.rob006.net/widgets/flarum2/cs/flarum-statistics/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-statistics/cs/) |
| [`flarum/sticky`](https://github.com/flarum/sticky) | [![Stav překladu](https://weblate.rob006.net/widgets/flarum2/cs/flarum-sticky/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-sticky/cs/) |
| [`flarum/subscriptions`](https://github.com/flarum/subscriptions) | [![Stav překladu](https://weblate.rob006.net/widgets/flarum2/cs/flarum-subscriptions/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-subscriptions/cs/) |
| [`flarum/suspend`](https://github.com/flarum/suspend) | [![Stav překladu](https://weblate.rob006.net/widgets/flarum2/cs/flarum-suspend/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-suspend/cs/) |
| [`flarum/tags`](https://github.com/flarum/tags) | [![Stav překladu](https://weblate.rob006.net/widgets/flarum2/cs/flarum-tags/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-tags/cs/) |

<!-- flarum-extensions-list-stop -->

### Rozšíření od Friends of Flarum

<!-- fof-extensions-list-start -->

| Rozšíření | Stav |
| --- | --- |
| [`fof/analytics`](https://github.com/FriendsOfFlarum/analytics) | [![Stav překladu](https://weblate.rob006.net/widgets/flarum2/cs/fof-analytics/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-analytics/cs/) |
| [`fof/anti-spam`](https://github.com/FriendsOfFlarum/anti-spam) | [![Stav překladu](https://weblate.rob006.net/widgets/flarum2/cs/fof-anti-spam/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-anti-spam/cs/) |
| [`fof/badges`](https://github.com/FriendsOfFlarum/badges) | [![Stav překladu](https://weblate.rob006.net/widgets/flarum2/cs/fof-badges/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-badges/cs/) |
| [`fof/best-answer`](https://github.com/FriendsOfFlarum/best-answer) | [![Stav překladu](https://weblate.rob006.net/widgets/flarum2/cs/fof-best-answer/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-best-answer/cs/) |
| [`fof/blog`](https://github.com/FriendsOfFlarum/blog) | [![Stav překladu](https://weblate.rob006.net/widgets/flarum2/cs/fof-blog/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-blog/cs/) |
| [`fof/byobu`](https://github.com/FriendsOfFlarum/byobu) | [![Stav překladu](https://weblate.rob006.net/widgets/flarum2/cs/fof-byobu/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-byobu/cs/) |
| [`fof/cookie-consent`](https://github.com/FriendsOfFlarum/cookie-consent) | [![Stav překladu](https://weblate.rob006.net/widgets/flarum2/cs/fof-cookie-consent/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-cookie-consent/cs/) |
| [`fof/default-group`](https://github.com/FriendsOfFlarum/default-group) | [![Stav překladu](https://weblate.rob006.net/widgets/flarum2/cs/fof-default-group/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-default-group/cs/) |
| [`fof/discussion-thumbnail`](https://github.com/FriendsOfFlarum/discussion-thumbnail) | [![Stav překladu](https://weblate.rob006.net/widgets/flarum2/cs/fof-discussion-thumbnail/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-discussion-thumbnail/cs/) |
| [`fof/disposable-emails`](https://github.com/FriendsOfFlarum/disposable-emails) | [![Stav překladu](https://weblate.rob006.net/widgets/flarum2/cs/fof-disposable-emails/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-disposable-emails/cs/) |
| [`fof/drafts`](https://github.com/FriendsOfFlarum/drafts) | [![Stav překladu](https://weblate.rob006.net/widgets/flarum2/cs/fof-drafts/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-drafts/cs/) |
| [`fof/follow-tags`](https://github.com/FriendsOfFlarum/follow-tags) | [![Stav překladu](https://weblate.rob006.net/widgets/flarum2/cs/fof-follow-tags/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-follow-tags/cs/) |
| [`fof/formatting`](https://github.com/FriendsOfFlarum/formatting) | [![Stav překladu](https://weblate.rob006.net/widgets/flarum2/cs/fof-formatting/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-formatting/cs/) |
| [`fof/forum-statistics-widget`](https://github.com/FriendsOfFlarum/forum-statistics-widget) | [![Stav překladu](https://weblate.rob006.net/widgets/flarum2/cs/fof-forum-statistics-widget/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-forum-statistics-widget/cs/) |
| [`fof/frontpage`](https://github.com/FriendsOfFlarum/frontpage) | [![Stav překladu](https://weblate.rob006.net/widgets/flarum2/cs/fof-frontpage/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-frontpage/cs/) |
| [`fof/html-errors`](https://github.com/FriendsOfFlarum/html-errors) | [![Stav překladu](https://weblate.rob006.net/widgets/flarum2/cs/fof-html-errors/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-html-errors/cs/) |
| [`fof/impersonate`](https://github.com/FriendsOfFlarum/impersonate) | [![Stav překladu](https://weblate.rob006.net/widgets/flarum2/cs/fof-impersonate/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-impersonate/cs/) |
| [`fof/linguist`](https://github.com/FriendsOfFlarum/linguist) | [![Stav překladu](https://weblate.rob006.net/widgets/flarum2/cs/fof-linguist/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-linguist/cs/) |
| [`fof/links`](https://github.com/FriendsOfFlarum/links) | [![Stav překladu](https://weblate.rob006.net/widgets/flarum2/cs/fof-links/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-links/cs/) |
| [`fof/mailing`](https://github.com/FriendsOfFlarum/mailing) | [![Stav překladu](https://weblate.rob006.net/widgets/flarum2/cs/fof-mailing/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-mailing/cs/) |
| [`fof/masquerade`](https://github.com/FriendsOfFlarum/masquerade) | [![Stav překladu](https://weblate.rob006.net/widgets/flarum2/cs/fof-masquerade/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-masquerade/cs/) |
| [`fof/merge-discussions`](https://github.com/FriendsOfFlarum/merge-discussions) | [![Stav překladu](https://weblate.rob006.net/widgets/flarum2/cs/fof-merge-discussions/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-merge-discussions/cs/) |
| [`fof/moderator-notes`](https://github.com/FriendsOfFlarum/moderator-notes) | [![Stav překladu](https://weblate.rob006.net/widgets/flarum2/cs/fof-moderator-notes/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-moderator-notes/cs/) |
| [`fof/online-users-widget`](https://github.com/FriendsOfFlarum/online-users-widget) | [![Stav překladu](https://weblate.rob006.net/widgets/flarum2/cs/fof-online-users-widget/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-online-users-widget/cs/) |
| [`fof/pages`](https://github.com/FriendsOfFlarum/pages) | [![Stav překladu](https://weblate.rob006.net/widgets/flarum2/cs/fof-pages/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-pages/cs/) |
| [`fof/polls`](https://github.com/FriendsOfFlarum/polls) | [![Stav překladu](https://weblate.rob006.net/widgets/flarum2/cs/fof-polls/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-polls/cs/) |
| [`fof/profile-image-crop`](https://github.com/FriendsOfFlarum/profile-image-crop) | [![Stav překladu](https://weblate.rob006.net/widgets/flarum2/cs/fof-profile-image-crop/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-profile-image-crop/cs/) |
| [`fof/reactions`](https://github.com/FriendsOfFlarum/reactions) | [![Stav překladu](https://weblate.rob006.net/widgets/flarum2/cs/fof-reactions/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-reactions/cs/) |
| [`fof/recaptcha`](https://github.com/FriendsOfFlarum/recaptcha) | [![Stav překladu](https://weblate.rob006.net/widgets/flarum2/cs/fof-recaptcha/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-recaptcha/cs/) |
| [`fof/share-social`](https://github.com/FriendsOfFlarum/share-social) | [![Stav překladu](https://weblate.rob006.net/widgets/flarum2/cs/fof-share-social/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-share-social/cs/) |
| [`fof/socialprofile`](https://github.com/FriendsOfFlarum/socialprofile) | [![Stav překladu](https://weblate.rob006.net/widgets/flarum2/cs/fof-socialprofile/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-socialprofile/cs/) |
| [`fof/split`](https://github.com/FriendsOfFlarum/split) | [![Stav překladu](https://weblate.rob006.net/widgets/flarum2/cs/fof-split/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-split/cs/) |
| [`fof/subscribed`](https://github.com/FriendsOfFlarum/subscribed) | [![Stav překladu](https://weblate.rob006.net/widgets/flarum2/cs/fof-subscribed/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-subscribed/cs/) |
| [`fof/terms`](https://github.com/FriendsOfFlarum/terms) | [![Stav překladu](https://weblate.rob006.net/widgets/flarum2/cs/fof-terms/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-terms/cs/) |
| [`fof/upload`](https://github.com/FriendsOfFlarum/upload) | [![Stav překladu](https://weblate.rob006.net/widgets/flarum2/cs/fof-upload/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-upload/cs/) |
| [`fof/user-bio`](https://github.com/FriendsOfFlarum/user-bio) | [![Stav překladu](https://weblate.rob006.net/widgets/flarum2/cs/fof-user-bio/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-user-bio/cs/) |
| [`fof/user-directory`](https://github.com/FriendsOfFlarum/user-directory) | [![Stav překladu](https://weblate.rob006.net/widgets/flarum2/cs/fof-user-directory/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-user-directory/cs/) |

<!-- fof-extensions-list-stop -->

### Komunitní rozšíření

<!-- various-extensions-list-start -->

| Rozšíření | Stav |
| --- | --- |
| [`datlechin/flarum-signup-button`](https://github.com/datlechin/flarum-signup-button) | [![Stav překladu](https://weblate.rob006.net/widgets/flarum2/cs/datlechin-signup-button/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/datlechin-signup-button/cs/) |
| [`datlechin/flarum-silent-edit`](https://github.com/datlechin/flarum-silent-edit) | [![Stav překladu](https://weblate.rob006.net/widgets/flarum2/cs/datlechin-silent-edit/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/datlechin-silent-edit/cs/) |
| [`michaelbelgium/flarum-discussion-views`](https://github.com/MichaelBelgium/flarum-discussion-views) | [![Stav překladu](https://weblate.rob006.net/widgets/flarum2/cs/michaelbelgium-discussion-views/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/michaelbelgium-discussion-views/cs/) |
| [`sycho/flarum-profile-cover`](https://github.com/SychO9/flarum-profile-cover) | [![Stav překladu](https://weblate.rob006.net/widgets/flarum2/cs/sycho-profile-cover/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/sycho-profile-cover/cs/) |

<!-- various-extensions-list-stop -->

### Prémiová rozšíření

<!-- premium-extensions-list-start -->

| Rozšíření | Stav |
| --- | --- |

<!-- premium-extensions-list-stop -->


## Poděkování

Tento jazykový balíček je součástí [překladatelského kolektivu Flarum](https://github.com/rob006-software/flarum-translations).

Překlady dat a časů pocházejí z [Day.js](https://github.com/iamkun/dayjs/blob/v1.11.23/src/locale/cs.js).
