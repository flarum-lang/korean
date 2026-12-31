# [Flarum](https://flarum.org/) 한국어 언어팩

[![Latest Stable Version](https://img.shields.io/packagist/v/flarum-lang/korean?color=success&label=stable)](https://packagist.org/packages/flarum-lang/korean)
[![License](https://img.shields.io/packagist/l/flarum-lang/korean)](https://packagist.org/packages/flarum-lang/korean)
[![Total Downloads](https://img.shields.io/packagist/dt/flarum-lang/korean)](https://packagist.org/packages/flarum-lang/korean/stats)
[![Monthly Downloads](https://img.shields.io/packagist/dm/flarum-lang/korean)](https://packagist.org/packages/flarum-lang/korean/stats)

Flarum과 인기 확장 기능의 한국어 번역입니다([전체 목록](#번역-상태)). Flarum <!-- flarum-version-start -->`2.0.0`<!-- flarum-version-stop --> 이상이 필요합니다.

[Read in English](https://github.com/flarum-lang/korean/blob/2.x/README.md)

<!-- flarum-lines-start -->

현재 **Flarum 2.x**용 언어팩을 보고 있습니다. 포럼에서 사용하는 버전은 관리자 패널의 대시보드에서 확인할 수 있습니다.

포럼에서 Flarum 1.x 버전을 사용하나요? [Flarum 1.x용 언어팩으로 이동](https://github.com/flarum-lang/korean/tree/master).

<!-- flarum-lines-stop -->


## 번역 참여

**[Weblate에서 한국어로 번역하기](https://weblate.rob006.net/languages/ko/flarum2/)**

번역은 Weblate에서 진행되며, 프로그래밍이나 Git 지식이 없어도 됩니다. [rob006-software/flarum-translations](https://github.com/rob006-software/flarum-translations/tree/flarum2) 저장소에 풀 리퀘스트를 보낼 수도 있습니다(`flarum2` 브랜치, `translations/ko/` 디렉터리). 이 저장소의 번역 파일은 수정하지 마세요. 자동으로 생성되므로 변경한 내용은 덮어써집니다.


## 관리자

<!-- maintainers-start -->

**이 언어팩에는 관리자가 없습니다.** 번역을 검토하는 사람이 없으며, 새 버전은 약 일주일 후 자동으로 게시됩니다.

이 언어를 알고 이 언어팩을 맡고 싶다면 [이 토론](https://discuss.flarum.org/d/27519-the-flarum-language-project)에 글을 남겨 주세요.

<!-- maintainers-stop -->


## 설치

[Composer](https://getcomposer.org/) 사용 시, 포럼 디렉터리에서 다음 명령을 실행하세요.

<!-- install-command-start -->

```console
composer require "flarum-lang/korean:*"
```

<!-- install-command-stop -->

[Extension Manager](https://github.com/flarum/extension-manager) 사용 시, 관리자 패널에서 `flarum-lang/korean` 패키지를 찾아 설치하세요.

그런 다음 관리자 패널에서 언어팩을 활성화하세요. *기본*(*Basics*) 페이지에서 기본 언어로 설정할 수 있습니다.


## 업데이트

```console
composer update flarum-lang/korean
php flarum cache:clear
```

Extension Manager는 캐시를 자동으로 삭제합니다.


## 불안정 버전

불안정 버전에는 검토 및 출시 전의 최신 번역이 포함되어 있습니다. Composer로 설치하세요.

<!-- unstable-command-start -->

```console
composer require "flarum-lang/korean:1.x-dev|2.x-dev"
php flarum cache:clear
```

<!-- unstable-command-stop -->

안정 버전으로 돌아가려면 [설치](#설치) 섹션의 명령을 실행하고 캐시를 삭제하세요.


## 문제 및 제안

[GitHub](https://github.com/flarum-lang/korean/issues) 또는 [포럼](https://discuss.flarum.org/d/34368)에 알려 주세요.


## 번역 상태

### Flarum 코어

| 구성 요소 | 상태 |
| --- | --- |
| [Core](https://github.com/flarum/flarum-core) | [![번역 상태](https://weblate.rob006.net/widgets/flarum2/ko/core/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/core/ko/) |
| Validation | [![번역 상태](https://weblate.rob006.net/widgets/flarum2/ko/validation/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/validation/ko/) |

### 공식 확장 기능

<!-- flarum-extensions-list-start -->

| 확장 기능 | 상태 |
| --- | --- |
| [`flarum/akismet`](https://github.com/flarum/akismet) | [![번역 상태](https://weblate.rob006.net/widgets/flarum2/ko/flarum-akismet/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-akismet/ko/) |
| [`flarum/approval`](https://github.com/flarum/approval) | [![번역 상태](https://weblate.rob006.net/widgets/flarum2/ko/flarum-approval/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-approval/ko/) |
| [`flarum/bbcode`](https://github.com/flarum/bbcode) | [![번역 상태](https://weblate.rob006.net/widgets/flarum2/ko/flarum-bbcode/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-bbcode/ko/) |
| [`flarum/emoji`](https://github.com/flarum/emoji) | [![번역 상태](https://weblate.rob006.net/widgets/flarum2/ko/flarum-emoji/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-emoji/ko/) |
| [`flarum/extension-manager`](https://github.com/flarum/extension-manager) | [![번역 상태](https://weblate.rob006.net/widgets/flarum2/ko/flarum-extension-manager/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-extension-manager/ko/) |
| [`flarum/flags`](https://github.com/flarum/flags) | [![번역 상태](https://weblate.rob006.net/widgets/flarum2/ko/flarum-flags/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-flags/ko/) |
| [`flarum/likes`](https://github.com/flarum/likes) | [![번역 상태](https://weblate.rob006.net/widgets/flarum2/ko/flarum-likes/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-likes/ko/) |
| [`flarum/lock`](https://github.com/flarum/lock) | [![번역 상태](https://weblate.rob006.net/widgets/flarum2/ko/flarum-lock/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-lock/ko/) |
| [`flarum/markdown`](https://github.com/flarum/markdown) | [![번역 상태](https://weblate.rob006.net/widgets/flarum2/ko/flarum-markdown/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-markdown/ko/) |
| [`flarum/mentions`](https://github.com/flarum/mentions) | [![번역 상태](https://weblate.rob006.net/widgets/flarum2/ko/flarum-mentions/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-mentions/ko/) |
| [`flarum/nicknames`](https://github.com/flarum/nicknames) | [![번역 상태](https://weblate.rob006.net/widgets/flarum2/ko/flarum-nicknames/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-nicknames/ko/) |
| [`flarum/pusher`](https://github.com/flarum/pusher) | [![번역 상태](https://weblate.rob006.net/widgets/flarum2/ko/flarum-pusher/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-pusher/ko/) |
| [`flarum/statistics`](https://github.com/flarum/statistics) | [![번역 상태](https://weblate.rob006.net/widgets/flarum2/ko/flarum-statistics/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-statistics/ko/) |
| [`flarum/sticky`](https://github.com/flarum/sticky) | [![번역 상태](https://weblate.rob006.net/widgets/flarum2/ko/flarum-sticky/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-sticky/ko/) |
| [`flarum/subscriptions`](https://github.com/flarum/subscriptions) | [![번역 상태](https://weblate.rob006.net/widgets/flarum2/ko/flarum-subscriptions/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-subscriptions/ko/) |
| [`flarum/suspend`](https://github.com/flarum/suspend) | [![번역 상태](https://weblate.rob006.net/widgets/flarum2/ko/flarum-suspend/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-suspend/ko/) |
| [`flarum/tags`](https://github.com/flarum/tags) | [![번역 상태](https://weblate.rob006.net/widgets/flarum2/ko/flarum-tags/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/flarum-tags/ko/) |

<!-- flarum-extensions-list-stop -->

### Friends of Flarum 확장 기능

<!-- fof-extensions-list-start -->

| 확장 기능 | 상태 |
| --- | --- |
| [`fof/masquerade`](https://github.com/FriendsOfFlarum/masquerade) | [![번역 상태](https://weblate.rob006.net/widgets/flarum2/ko/fof-masquerade/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/fof-masquerade/ko/) |

<!-- fof-extensions-list-stop -->

### 커뮤니티 확장 기능

<!-- various-extensions-list-start -->

| 확장 기능 | 상태 |
| --- | --- |
| [`acpl/flarum-lscache`](https://github.com/android-com-pl/flarum-lscache) | [![번역 상태](https://weblate.rob006.net/widgets/flarum2/ko/acpl-lscache/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/acpl-lscache/ko/) |
| [`datlechin/flarum-posted-on`](https://github.com/datlechin/flarum-posted-on) | [![번역 상태](https://weblate.rob006.net/widgets/flarum2/ko/datlechin-posted-on/svg-badge.svg)](https://weblate.rob006.net/projects/flarum2/datlechin-posted-on/ko/) |

<!-- various-extensions-list-stop -->

### 프리미엄 확장 기능

<!-- premium-extensions-list-start -->

| 확장 기능 | 상태 |
| --- | --- |

<!-- premium-extensions-list-stop -->


## 크레딧

이 언어팩은 [Flarum 번역 프로젝트](https://github.com/rob006-software/flarum-translations)의 일부입니다.

날짜 번역은 [Day.js](https://github.com/iamkun/dayjs/blob/v1.11.23/src/locale/ko.js)에서 가져왔습니다.
