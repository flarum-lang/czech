# Český jazykový balíček pro [Flarum](https://flarum.org/)

[![Latest Stable Version](https://img.shields.io/packagist/v/flarum-lang/czech?color=success&label=stable)](https://packagist.org/packages/flarum-lang/czech)
[![License](https://img.shields.io/packagist/l/flarum-lang/czech)](https://packagist.org/packages/flarum-lang/czech)
[![Total Downloads](https://img.shields.io/packagist/dt/flarum-lang/czech)](https://packagist.org/packages/flarum-lang/czech/stats)
[![Monthly Downloads](https://img.shields.io/packagist/dm/flarum-lang/czech)](https://packagist.org/packages/flarum-lang/czech/stats)

České překlady pro Flarum a oblíbená rozšíření ([úplný seznam](#stav-překladů)). Vyžaduje Flarum <!-- flarum-version-start -->`1.4.0`<!-- flarum-version-stop --> nebo novější.

[Read in English](https://github.com/flarum-lang/czech/blob/master/README.md)

<!-- flarum-lines-start -->

Prohlížíte si jazykový balíček pro **Flarum 1.x**. Jakou verzi používá vaše fórum, zjistíte na nástěnce v administraci.

Používá vaše fórum Flarum 2.x? [Přejít na jazykový balíček pro Flarum 2.x](https://github.com/flarum-lang/czech/tree/2.x).

<!-- flarum-lines-stop -->


## Překládání

**[Překládat do češtiny na Weblate](https://weblate.rob006.net/languages/cs/flarum/)**

Překlady vznikají na Weblate, není potřeba umět programovat ani znát Git. Můžete také otevřít pull request v [rob006-software/flarum-translations](https://github.com/rob006-software/flarum-translations/tree/master) (větev `master`, adresář `translations/cs/`). Neupravujte soubory s překlady v tomto repozitáři: generují se automaticky a vaše změny by byly přepsány.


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

Po aktualizaci pomocí Extension Manageru vymažte mezipaměť v administraci: otevřete na nástěnce nabídku *Nástroje* (*Tools*) a zvolte *Vymazat mezipaměť* (*Clear Cache*).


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
| [Core](https://github.com/flarum/flarum-core) | [![Stav překladu](https://weblate.rob006.net/widgets/flarum/cs/core/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/core/cs/) |
| Validation | [![Stav překladu](https://weblate.rob006.net/widgets/flarum/cs/validation/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/validation/cs/) |

### Oficiální rozšíření

<!-- flarum-extensions-list-start -->

| Rozšíření | Stav |
| --- | --- |
| [`flarum/akismet`](https://github.com/flarum/akismet) | [![Stav překladu](https://weblate.rob006.net/widgets/flarum/cs/flarum-akismet/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/flarum-akismet/cs/) |
| [`flarum/approval`](https://github.com/flarum/approval) | [![Stav překladu](https://weblate.rob006.net/widgets/flarum/cs/flarum-approval/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/flarum-approval/cs/) |
| [`flarum/bbcode`](https://github.com/flarum/bbcode) | [![Stav překladu](https://weblate.rob006.net/widgets/flarum/cs/flarum-bbcode/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/flarum-bbcode/cs/) |
| [`flarum/emoji`](https://github.com/flarum/emoji) | [![Stav překladu](https://weblate.rob006.net/widgets/flarum/cs/flarum-emoji/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/flarum-emoji/cs/) |
| [`flarum/extension-manager`](https://github.com/flarum/extension-manager) | [![Stav překladu](https://weblate.rob006.net/widgets/flarum/cs/flarum-extension-manager/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/flarum-extension-manager/cs/) |
| [`flarum/flags`](https://github.com/flarum/flags) | [![Stav překladu](https://weblate.rob006.net/widgets/flarum/cs/flarum-flags/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/flarum-flags/cs/) |
| [`flarum/gdpr`](https://github.com/flarum/gdpr) | [![Stav překladu](https://weblate.rob006.net/widgets/flarum/cs/flarum-gdpr/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/flarum-gdpr/cs/) |
| [`flarum/likes`](https://github.com/flarum/likes) | [![Stav překladu](https://weblate.rob006.net/widgets/flarum/cs/flarum-likes/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/flarum-likes/cs/) |
| [`flarum/lock`](https://github.com/flarum/lock) | [![Stav překladu](https://weblate.rob006.net/widgets/flarum/cs/flarum-lock/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/flarum-lock/cs/) |
| [`flarum/markdown`](https://github.com/flarum/markdown) | [![Stav překladu](https://weblate.rob006.net/widgets/flarum/cs/flarum-markdown/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/flarum-markdown/cs/) |
| [`flarum/mentions`](https://github.com/flarum/mentions) | [![Stav překladu](https://weblate.rob006.net/widgets/flarum/cs/flarum-mentions/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/flarum-mentions/cs/) |
| [`flarum/nicknames`](https://github.com/flarum/nicknames) | [![Stav překladu](https://weblate.rob006.net/widgets/flarum/cs/flarum-nicknames/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/flarum-nicknames/cs/) |
| [`flarum/pusher`](https://github.com/flarum/pusher) | [![Stav překladu](https://weblate.rob006.net/widgets/flarum/cs/flarum-pusher/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/flarum-pusher/cs/) |
| [`flarum/statistics`](https://github.com/flarum/statistics) | [![Stav překladu](https://weblate.rob006.net/widgets/flarum/cs/flarum-statistics/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/flarum-statistics/cs/) |
| [`flarum/sticky`](https://github.com/flarum/sticky) | [![Stav překladu](https://weblate.rob006.net/widgets/flarum/cs/flarum-sticky/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/flarum-sticky/cs/) |
| [`flarum/subscriptions`](https://github.com/flarum/subscriptions) | [![Stav překladu](https://weblate.rob006.net/widgets/flarum/cs/flarum-subscriptions/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/flarum-subscriptions/cs/) |
| [`flarum/suspend`](https://github.com/flarum/suspend) | [![Stav překladu](https://weblate.rob006.net/widgets/flarum/cs/flarum-suspend/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/flarum-suspend/cs/) |
| [`flarum/tags`](https://github.com/flarum/tags) | [![Stav překladu](https://weblate.rob006.net/widgets/flarum/cs/flarum-tags/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/flarum-tags/cs/) |

<!-- flarum-extensions-list-stop -->

### Rozšíření od Friends of Flarum

<!-- fof-extensions-list-start -->

| Rozšíření | Stav |
| --- | --- |
| [`fof/analytics`](https://github.com/FriendsOfFlarum/analytics) | [![Stav překladu](https://weblate.rob006.net/widgets/flarum/cs/fof-analytics/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-analytics/cs/) |
| [`fof/badges`](https://github.com/FriendsOfFlarum/badges) | [![Stav překladu](https://weblate.rob006.net/widgets/flarum/cs/fof-badges/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-badges/cs/) |
| [`fof/best-answer`](https://github.com/FriendsOfFlarum/best-answer) | [![Stav překladu](https://weblate.rob006.net/widgets/flarum/cs/fof-best-answer/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-best-answer/cs/) |
| [`fof/blog`](https://github.com/FriendsOfFlarum/blog) | [![Stav překladu](https://weblate.rob006.net/widgets/flarum/cs/fof-blog/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-blog/cs/) |
| [`fof/byobu`](https://github.com/FriendsOfFlarum/byobu) | [![Stav překladu](https://weblate.rob006.net/widgets/flarum/cs/fof-byobu/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-byobu/cs/) |
| [`fof/cookie-consent`](https://github.com/FriendsOfFlarum/cookie-consent) | [![Stav překladu](https://weblate.rob006.net/widgets/flarum/cs/fof-cookie-consent/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-cookie-consent/cs/) |
| [`fof/custom-footer`](https://github.com/FriendsOfFlarum/custom-footer) | [![Stav překladu](https://weblate.rob006.net/widgets/flarum/cs/fof-custom-footer/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-custom-footer/cs/) |
| [`fof/default-group`](https://github.com/FriendsOfFlarum/default-group) | [![Stav překladu](https://weblate.rob006.net/widgets/flarum/cs/fof-default-group/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-default-group/cs/) |
| [`fof/discussion-thumbnail`](https://github.com/FriendsOfFlarum/discussion-thumbnail) | [![Stav překladu](https://weblate.rob006.net/widgets/flarum/cs/fof-discussion-thumbnail/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-discussion-thumbnail/cs/) |
| [`fof/disposable-emails`](https://github.com/FriendsOfFlarum/disposable-emails) | [![Stav překladu](https://weblate.rob006.net/widgets/flarum/cs/fof-disposable-emails/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-disposable-emails/cs/) |
| [`fof/drafts`](https://github.com/FriendsOfFlarum/drafts) | [![Stav překladu](https://weblate.rob006.net/widgets/flarum/cs/fof-drafts/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-drafts/cs/) |
| [`fof/follow-tags`](https://github.com/FriendsOfFlarum/follow-tags) | [![Stav překladu](https://weblate.rob006.net/widgets/flarum/cs/fof-follow-tags/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-follow-tags/cs/) |
| [`fof/formatting`](https://github.com/FriendsOfFlarum/formatting) | [![Stav překladu](https://weblate.rob006.net/widgets/flarum/cs/fof-formatting/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-formatting/cs/) |
| [`fof/forum-statistics-widget`](https://github.com/FriendsOfFlarum/forum-statistics-widget) | [![Stav překladu](https://weblate.rob006.net/widgets/flarum/cs/fof-forum-statistics-widget/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-forum-statistics-widget/cs/) |
| [`fof/frontpage`](https://github.com/FriendsOfFlarum/frontpage) | [![Stav překladu](https://weblate.rob006.net/widgets/flarum/cs/fof-frontpage/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-frontpage/cs/) |
| [`fof/html-errors`](https://github.com/FriendsOfFlarum/html-errors) | [![Stav překladu](https://weblate.rob006.net/widgets/flarum/cs/fof-html-errors/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-html-errors/cs/) |
| [`fof/impersonate`](https://github.com/FriendsOfFlarum/impersonate) | [![Stav překladu](https://weblate.rob006.net/widgets/flarum/cs/fof-impersonate/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-impersonate/cs/) |
| [`fof/linguist`](https://github.com/FriendsOfFlarum/linguist) | [![Stav překladu](https://weblate.rob006.net/widgets/flarum/cs/fof-linguist/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-linguist/cs/) |
| [`fof/links`](https://github.com/FriendsOfFlarum/links) | [![Stav překladu](https://weblate.rob006.net/widgets/flarum/cs/fof-links/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-links/cs/) |
| [`fof/mailing`](https://github.com/FriendsOfFlarum/mailing) | [![Stav překladu](https://weblate.rob006.net/widgets/flarum/cs/fof-mailing/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-mailing/cs/) |
| [`fof/merge-discussions`](https://github.com/FriendsOfFlarum/merge-discussions) | [![Stav překladu](https://weblate.rob006.net/widgets/flarum/cs/fof-merge-discussions/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-merge-discussions/cs/) |
| [`fof/moderator-notes`](https://github.com/FriendsOfFlarum/moderator-notes) | [![Stav překladu](https://weblate.rob006.net/widgets/flarum/cs/fof-moderator-notes/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-moderator-notes/cs/) |
| [`fof/nightmode`](https://github.com/FriendsOfFlarum/nightmode) | [![Stav překladu](https://weblate.rob006.net/widgets/flarum/cs/fof-nightmode/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-nightmode/cs/) |
| [`fof/online-users-widget`](https://github.com/FriendsOfFlarum/online-users-widget) | [![Stav překladu](https://weblate.rob006.net/widgets/flarum/cs/fof-online-users-widget/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-online-users-widget/cs/) |
| [`fof/pages`](https://github.com/FriendsOfFlarum/pages) | [![Stav překladu](https://weblate.rob006.net/widgets/flarum/cs/fof-pages/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-pages/cs/) |
| [`fof/polls`](https://github.com/FriendsOfFlarum/polls) | [![Stav překladu](https://weblate.rob006.net/widgets/flarum/cs/fof-polls/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-polls/cs/) |
| [`fof/profile-image-crop`](https://github.com/FriendsOfFlarum/profile-image-crop) | [![Stav překladu](https://weblate.rob006.net/widgets/flarum/cs/fof-profile-image-crop/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-profile-image-crop/cs/) |
| [`fof/reactions`](https://github.com/FriendsOfFlarum/reactions) | [![Stav překladu](https://weblate.rob006.net/widgets/flarum/cs/fof-reactions/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-reactions/cs/) |
| [`fof/recaptcha`](https://github.com/FriendsOfFlarum/recaptcha) | [![Stav překladu](https://weblate.rob006.net/widgets/flarum/cs/fof-recaptcha/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-recaptcha/cs/) |
| [`fof/share-social`](https://github.com/FriendsOfFlarum/share-social) | [![Stav překladu](https://weblate.rob006.net/widgets/flarum/cs/fof-share-social/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-share-social/cs/) |
| [`fof/socialprofile`](https://github.com/FriendsOfFlarum/socialprofile) | [![Stav překladu](https://weblate.rob006.net/widgets/flarum/cs/fof-socialprofile/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-socialprofile/cs/) |
| [`fof/split`](https://github.com/FriendsOfFlarum/split) | [![Stav překladu](https://weblate.rob006.net/widgets/flarum/cs/fof-split/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-split/cs/) |
| [`fof/subscribed`](https://github.com/FriendsOfFlarum/subscribed) | [![Stav překladu](https://weblate.rob006.net/widgets/flarum/cs/fof-subscribed/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-subscribed/cs/) |
| [`fof/terms`](https://github.com/FriendsOfFlarum/terms) | [![Stav překladu](https://weblate.rob006.net/widgets/flarum/cs/fof-terms/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-terms/cs/) |
| [`fof/upload`](https://github.com/FriendsOfFlarum/upload) | [![Stav překladu](https://weblate.rob006.net/widgets/flarum/cs/fof-upload/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-upload/cs/) |
| [`fof/user-bio`](https://github.com/FriendsOfFlarum/user-bio) | [![Stav překladu](https://weblate.rob006.net/widgets/flarum/cs/fof-user-bio/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-user-bio/cs/) |
| [`fof/user-directory`](https://github.com/FriendsOfFlarum/user-directory) | [![Stav překladu](https://weblate.rob006.net/widgets/flarum/cs/fof-user-directory/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/fof-user-directory/cs/) |

<!-- fof-extensions-list-stop -->

### Komunitní rozšíření

<!-- various-extensions-list-start -->

| Rozšíření | Stav |
| --- | --- |
| [`acpl/mobile-tab`](https://github.com/android-com-pl/mobile-tab) | [![Stav překladu](https://weblate.rob006.net/widgets/flarum/cs/acpl-mobile-tab/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/acpl-mobile-tab/cs/) |
| [`askvortsov/flarum-markdown-tables`](https://github.com/askvortsov1/flarum-markdown-tables) | [![Stav překladu](https://weblate.rob006.net/widgets/flarum/cs/askvortsov-markdown-tables/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/askvortsov-markdown-tables/cs/) |
| [`askvortsov/flarum-rich-text`](https://github.com/askvortsov1/flarum-rich-text) | [![Stav překladu](https://weblate.rob006.net/widgets/flarum/cs/askvortsov-rich-text/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/askvortsov-rich-text/cs/) |
| [`blomstra/fontawesome`](https://github.com/blomstra/flarum-ext-fontawesome) | [![Stav překladu](https://weblate.rob006.net/widgets/flarum/cs/blomstra-fontawesome/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/blomstra-fontawesome/cs/) |
| [`blomstra/mark-unread`](https://github.com/blomstra/flarum-ext-mark-unread) | [![Stav překladu](https://weblate.rob006.net/widgets/flarum/cs/blomstra-mark-unread/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/blomstra-mark-unread/cs/) |
| [`blomstra/sort-order-toggle`](https://github.com/blomstra/flarum-ext-sort-order-toggle) | [![Stav překladu](https://weblate.rob006.net/widgets/flarum/cs/blomstra-sort-order-toggle/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/blomstra-sort-order-toggle/cs/) |
| [`cadiducho/bbcode`](https://github.com/EdorasMinecraft/BBcode) | [![Stav překladu](https://weblate.rob006.net/widgets/flarum/cs/cadiducho-bbcode/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/cadiducho-bbcode/cs/) |
| [`clarkwinkelmann/flarum-ext-author-change`](https://github.com/clarkwinkelmann/flarum-ext-author-change) | [![Stav překladu](https://weblate.rob006.net/widgets/flarum/cs/clarkwinkelmann-author-change/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/clarkwinkelmann-author-change/cs/) |
| [`clarkwinkelmann/flarum-ext-emojionearea`](https://github.com/clarkwinkelmann/flarum-ext-emojionearea) | [![Stav překladu](https://weblate.rob006.net/widgets/flarum/cs/clarkwinkelmann-emojionearea/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/clarkwinkelmann-emojionearea/cs/) |
| [`clarkwinkelmann/flarum-ext-ipsum-autocomplete`](https://github.com/clarkwinkelmann/flarum-ext-ipsum-autocomplete) | [![Stav překladu](https://weblate.rob006.net/widgets/flarum/cs/clarkwinkelmann-ipsum-autocomplete/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/clarkwinkelmann-ipsum-autocomplete/cs/) |
| [`datlechin/flarum-copy-links`](https://github.com/datlechin/flarum-copy-links) | [![Stav překladu](https://weblate.rob006.net/widgets/flarum/cs/datlechin-copy-links/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/datlechin-copy-links/cs/) |
| [`datlechin/flarum-signup-button`](https://github.com/datlechin/flarum-signup-button) | [![Stav překladu](https://weblate.rob006.net/widgets/flarum/cs/datlechin-signup-button/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/datlechin-signup-button/cs/) |
| [`datlechin/flarum-silent-edit`](https://github.com/datlechin/flarum-silent-edit) | [![Stav překladu](https://weblate.rob006.net/widgets/flarum/cs/datlechin-silent-edit/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/datlechin-silent-edit/cs/) |
| [`davwheat/custom-sidenav-links`](https://github.com/davwheat/flarum-ext-custom-sidenav-links) | [![Stav překladu](https://weblate.rob006.net/widgets/flarum/cs/davwheat-custom-sidenav-links/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/davwheat-custom-sidenav-links/cs/) |
| [`justoverclock/discussion-hero-showtags`](https://github.com/justoverclockl/discussion-hero-showtags) | [![Stav překladu](https://weblate.rob006.net/widgets/flarum/cs/justoverclock-discussion-hero-showtags/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-discussion-hero-showtags/cs/) |
| [`justoverclock/flarum-ext-hashtag`](https://github.com/justoverclockl/flarum-ext-hashtag) | [![Stav překladu](https://weblate.rob006.net/widgets/flarum/cs/justoverclock-hashtag/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-hashtag/cs/) |
| [`katosdev/signature`](https://github.com/katosdev/signature) | [![Stav překladu](https://weblate.rob006.net/widgets/flarum/cs/katosdev-signature/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/katosdev-signature/cs/) |
| [`matteociaroni/flarum-public-suspensions`](https://github.com/matteociaroni/flarum-public-suspensions) | [![Stav překladu](https://weblate.rob006.net/widgets/flarum/cs/matteociaroni-public-suspensions/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/matteociaroni-public-suspensions/cs/) |
| [`michaelbelgium/flarum-discussion-views`](https://github.com/MichaelBelgium/flarum-discussion-views) | [![Stav překladu](https://weblate.rob006.net/widgets/flarum/cs/michaelbelgium-discussion-views/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/michaelbelgium-discussion-views/cs/) |
| [`nearata/flarum-ext-signup-confirm-password`](https://github.com/Nearata/flarum-ext-signup-confirm-password) | [![Stav překladu](https://weblate.rob006.net/widgets/flarum/cs/nearata-signup-confirm-password/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/nearata-signup-confirm-password/cs/) |
| [`sycho/flarum-profile-cover`](https://github.com/SychO9/flarum-profile-cover) | [![Stav překladu](https://weblate.rob006.net/widgets/flarum/cs/sycho-profile-cover/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/sycho-profile-cover/cs/) |
| [`webbinaro/flarum-calendar`](https://github.com/eddiewebb/flarum-calendar) | [![Stav překladu](https://weblate.rob006.net/widgets/flarum/cs/webbinaro-calendar/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/webbinaro-calendar/cs/) |

<!-- various-extensions-list-stop -->

### Prémiová rozšíření

<!-- premium-extensions-list-start -->

| Rozšíření | Stav |
| --- | --- |
| [`justoverclock/website-live-screenshot`](https://flarum.org/extension/justoverclock/website-live-screenshot) | [![Stav překladu](https://weblate.rob006.net/widgets/flarum/cs/justoverclock-website-live-screenshot/svg-badge.svg)](https://weblate.rob006.net/projects/flarum/justoverclock-website-live-screenshot/cs/) |

<!-- premium-extensions-list-stop -->


## Poděkování

Tento jazykový balíček je součástí [překladatelského kolektivu Flarum](https://github.com/rob006-software/flarum-translations).

Překlady dat a časů pocházejí z [Day.js](https://github.com/iamkun/dayjs/blob/v1.11.23/src/locale/cs.js).
