<html>
<body>
<html>
<body>
<!--StartFragment--><h2>1. Ziel der Implementierung</h2><p>Das Combination-Modul ermöglicht es Nutzern, bereits gespeicherte Kleidungsstücke zu Outfits zusammenzustellen und in PostgreSQL zu speichern. Es unterstützt das Erstellen, Abrufen, Bearbeiten und Löschen von Kombinationen (CRUD). Die Implementierung orientiert sich am bestehenden Item-Modul.</p><h2>2. Verwendete Technologien</h2><div><div><div>

Technologie | Aufgabe
-- | --
Java | Programmiersprache
Spring Boot | Backend-Framework
Spring Data JPA | Datenbankzugriffe über Repositories
Jakarta Persistence | Definition von Entities und Beziehungen
Jakarta Validation | Validierung der Eingabedaten
Hibernate | Abbildung von Java-Objekten auf Datenbanktabellen
PostgreSQL | Relationale Datenbank
Docker | Bereitstellung der Datenbank
REST / JSON | HTTP-Schnittstelle und Datenaustausch
PowerShell | Manuelle API-Tests
React | Frontend (Anbindung des Combination-Moduls noch offem

# ## 3. Package-Struktur
 Pfad: backend/src/main/java/com/example/backend/combination

</div></div></div><!--EndFragment-->
</body>
</html>
<!--StartFragment--><div id="root" style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px; scrollbar-color: oklab(0.946017 0.0000430942 0.0000189543 / 0.3) rgba(0, 0, 0, 0); scrollbar-width: thin; height: 100svh; color: rgb(237, 237, 237); font-family: -apple-system-body, ui-sans-serif, -apple-system, system-ui, &quot;Segoe UI&quot;, Helvetica, &quot;Apple Color Emoji&quot;, Arial, sans-serif, &quot;Segoe UI Emoji&quot;, &quot;Segoe UI Symbol&quot;; font-size: medium; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; caret-color: rgb(237, 237, 237); white-space: normal; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><div data-app-shell-compact-page-gutter="false" data-app-shell-page-surface="false" data-app-shell-feature-navigation="true" data-app-shell-frame="true" data-app-shell-application-menu-bar="false" data-app-shell-responsive-sidebar="true" data-app-shell-sidebar-open="false" data-app-shell-trailing-sidebar-visible="false" class="relative flex flex-col [--app-shell-left-panel-width:var(--app-shell-animated-left-panel-width)] [--app-shell-titlebar-height:var(--height-toolbar)] max-[768px]:[--app-shell-left-panel-width:0px] min-[768px]:bg-(--app-color-background-shell) min-[768px]:[--sidebar-navigation-padding-x:8px] [--app-shell-main-surface-end-radius:var(--app-shell-window-radius,0px)]" data-app-shell-page-sidebar="false" data-app-shell-docking-peek="false" style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px; scrollbar-color: oklab(0.946017 0.0000430942 0.0000189543 / 0.3) rgba(0, 0, 0, 0); scrollbar-width: thin; position: relative; display: flex; flex-direction: column; --app-shell-left-panel-width: 52px; --app-shell-main-surface-end-radius: 16px; --app-shell-titlebar-height: calc(.25rem * 13); background-color: rgb(0, 0, 0); --sidebar-navigation-padding-x: 8px; --app-shell-navigation-rail-width: 52px; --app-shell-application-menu-height: 0px; --spacing-token-safe-header-left: 6px; --spacing-token-safe-header-right: 0px; width: 880px; height: 1046.15px; zoom: 1; --app-shell-root-banner-height: 0px; --app-shell-trailing-sidebar-width: 0px; --app-shell-animated-left-panel-width: 52px;"><div data-app-shell-workspace-row="true" class="relative flex max-h-full min-h-0 w-full flex-1" style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px; scrollbar-color: oklab(0.946017 0.0000430942 0.0000189543 / 0.3) rgba(0, 0, 0, 0); scrollbar-width: thin; position: relative; display: flex; max-height: 100%; min-height: 0px; width: 880px; flex: 1 1 0%;"><div class="relative flex min-h-0 min-w-0 flex-1 min-[768px]:before:pointer-events-none min-[768px]:before:absolute min-[768px]:before:inset-0 min-[768px]:before:start-(--app-shell-navigation-rail-width) min-[768px]:before:rounded-[var(--app-shell-window-radius,var(--radius-xl-base))] min-[768px]:before:bg-surface" data-app-shell-workspace="true" style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px; scrollbar-color: oklab(0.946017 0.0000430942 0.0000189543 / 0.3) rgba(0, 0, 0, 0); scrollbar-width: thin; position: relative; display: flex; min-height: 0px; min-width: 0px; flex: 1 1 0%;"><main id="_r_ob_" class="[--thread-floating-content-top-inset:calc(var(--spacing)*2)] [--thread-floating-content-bottom-inset:calc(var(--spacing)*2)] relative isolate flex min-h-0 min-w-0 flex-1 flex-col outline-none max-[768px]:border-l-0 overflow-visible bg-surface [clip-path:border-box] min-[768px]:rounded-none min-[768px]:[--app-shell-main-surface-clip-radius:max(var(--app-shell-main-surface-clip-start-radius),var(--app-shell-main-surface-clip-end-radius))] min-[768px]:[clip-path:inset(0_calc(var(--app-shell-main-surface-clip-end-radius)-var(--app-shell-main-surface-clip-radius))_0_calc(var(--app-shell-main-surface-clip-start-radius)-var(--app-shell-main-surface-clip-radius))_round_var(--app-shell-main-surface-clip-radius))] min-[768px]:rtl:[clip-path:inset(0_calc(var(--app-shell-main-surface-clip-start-radius)-var(--app-shell-main-surface-clip-radius))_0_calc(var(--app-shell-main-surface-clip-end-radius)-var(--app-shell-main-surface-clip-radius))_round_var(--app-shell-main-surface-clip-radius))] min-[768px]:[--app-shell-main-surface-clip-start-radius:var(--app-shell-window-radius,var(--radius-xl-base))] motion-safe:min-[768px]:transition-[--app-shell-main-surface-clip-start-radius] motion-safe:min-[768px]:duration-basic motion-safe:min-[768px]:ease-enter min-[768px]:[--app-shell-main-surface-clip-end-radius:var(--app-shell-main-surface-end-radius)]" data-codex-history-swipe-page="true" data-app-shell-main-surface="browser" tabindex="-1" style="box-sizing: border-box; border-width: 0px; border-style: solid; border-top-color: initial; border-right-color: initial; border-bottom-color: initial; border-left-color: oklab(0 0 0 / 0); border-image: initial; margin: 0px; padding: 0px; scrollbar-color: oklab(0.946017 0.0000430942 0.0000189543 / 0.3) rgba(0, 0, 0, 0); scrollbar-width: thin; position: relative; isolation: isolate; display: flex; min-height: 0px; min-width: 0px; flex: 1 1 0%; flex-direction: column; overflow: visible; background-color: rgb(14, 14, 14); --tw-outline-style: none; outline-style: none; --thread-floating-content-bottom-inset: calc(.25rem * 2); --thread-floating-content-top-inset: calc(.25rem * 2); clip-path: inset(0px round 16px); border-radius: 0px; --app-shell-main-surface-clip-end-radius: 16px; --app-shell-main-surface-clip-radius: max(16px, 16px); --app-shell-main-surface-clip-start-radius: 16px; transition-property: --app-shell-main-surface-clip-start-radius; transition-timing-function: cubic-bezier(0.19, 1, 0.22, 1); transition-duration: 0.15s; --tw-duration: .15s; --tw-ease: cubic-bezier(.19, 1, .22, 1); --app-shell-page-banner-height: 0px; --right-panel-composer-overlay-fit-reserve: 0 0 62px; --right-panel-composer-overlay-height: 102px; --right-panel-composer-overlay-reserve: 118px; --right-panel-composer-overlay-top-reserve: 0px;"><div class="relative isolate flex min-h-0 flex-1 overflow-hidden" style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px; scrollbar-color: oklab(0.946017 0.0000430942 0.0000189543 / 0.3) rgba(0, 0, 0, 0); scrollbar-width: thin; position: relative; isolation: isolate; display: flex; min-height: 0px; flex: 1 1 0%; overflow: hidden;"><div class="relative flex min-h-0 min-w-0 flex-1 flex-col overflow-hidden [--app-shell-animated-left-panel-width:0px] [--app-shell-left-panel-width:0px]" data-app-shell-main-content-layout="thread-edge-scroll" data-app-shell-right-panel-full-width="true" style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px; scrollbar-color: oklab(0.946017 0.0000430942 0.0000189543 / 0.3) rgba(0, 0, 0, 0); scrollbar-width: thin; position: relative; display: flex; min-height: 0px; min-width: 0px; flex: 1 1 0%; flex-direction: column; overflow: hidden; --app-shell-animated-left-panel-width: 0px; --app-shell-left-panel-width: 0px;"><div class="relative mt-(--app-shell-main-content-frame-top-offset) flex min-h-0 min-w-full flex-1 flex-col @container/app-shell-main-content [--thread-docked-panel-header-overlap:calc((var(--thread-floating-content-top-inset)-var(--spacing)*2)*var(--thread-docked-header-overlap-factor,0))] [--thread-content-top-inset:calc(var(--spacing)*8)] [--app-shell-content-fade-opacity:0] [--app-shell-main-content-frame-top-offset:var(--height-toolbar)] [--app-shell-main-content-top-offset:calc(var(--app-shell-root-banner-height,0px)+var(--app-shell-application-menu-height)+var(--app-shell-main-content-frame-top-offset)+var(--app-shell-main-toolbar-height))]" style="box-sizing: border-box; border: 0px solid; margin: 52px 0px 0px; padding: 0px; scrollbar-color: oklab(0.946017 0.0000430942 0.0000189543 / 0.3) rgba(0, 0, 0, 0); scrollbar-width: thin; container: app-shell-main-content / inline-size; position: relative; display: flex; min-height: 0px; min-width: 100%; flex: 1 1 0%; flex-direction: column; --app-shell-content-fade-opacity: 0; --app-shell-main-content-frame-top-offset: calc(.25rem * 13); --app-shell-main-content-top-offset: calc(0px + 0px + calc(.25rem * 13) + 0px); --thread-content-top-inset: calc(.25rem * 8); --thread-docked-panel-header-overlap: calc((calc(.25rem * 2) - .25rem * 2) * 1); width: 828px;"><div class="relative flex min-h-0 flex-1 [--thread-content-responsive-max-width:var(--thread-content-expanded-max-width,inherit)] @max-thread-expanded/app-shell-main-content:[--thread-content-responsive-max-width:var(--thread-content-compact-max-width,inherit)]" style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px; scrollbar-color: oklab(0.946017 0.0000430942 0.0000189543 / 0.3) rgba(0, 0, 0, 0); scrollbar-width: thin; position: relative; display: flex; min-height: 0px; flex: 1 1 0%; --thread-content-responsive-max-width: 40rem;"><div class="flex h-full min-h-0 min-w-0 flex-1 flex-col outline-none" data-app-shell-focus-area="main" style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px; scrollbar-color: oklab(0.946017 0.0000430942 0.0000189543 / 0.3) rgba(0, 0, 0, 0); scrollbar-width: thin; display: flex; height: 994.159px; min-height: 0px; min-width: 0px; flex: 1 1 0%; flex-direction: column; --tw-outline-style: none; outline-style: none;"><div class="relative flex h-full min-h-0 w-full flex-1 flex-col" style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px; scrollbar-color: oklab(0.946017 0.0000430942 0.0000189543 / 0.3) rgba(0, 0, 0, 0); scrollbar-width: thin; position: relative; display: flex; height: 994.159px; min-height: 0px; width: 827.993px; flex: 1 1 0%; flex-direction: column;"><div class="relative h-full min-h-0" style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px; scrollbar-color: oklab(0.946017 0.0000430942 0.0000189543 / 0.3) rgba(0, 0, 0, 0); scrollbar-width: thin; position: relative; height: 994.159px; min-height: 0px;"><div class="relative h-full min-h-0" style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px; scrollbar-color: oklab(0.946017 0.0000430942 0.0000189543 / 0.3) rgba(0, 0, 0, 0); scrollbar-width: thin; position: relative; height: 994.159px; min-height: 0px;"><div class="relative flex h-full flex-col transition-[padding-right] duration-relaxed ease-basic motion-reduce:transition-none *:[--thread-floating-panel-width:initial]" style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px; scrollbar-color: oklab(0.946017 0.0000430942 0.0000189543 / 0.3) rgba(0, 0, 0, 0); scrollbar-width: thin; position: relative; display: flex; height: 994.159px; flex-direction: column; transition-property: padding-right; transition-timing-function: ease; transition-duration: 0.3s; --tw-duration: .3s; --tw-ease: ease;"><div class="flex min-h-0 flex-1 flex-col" style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px; scrollbar-color: oklab(0.946017 0.0000430942 0.0000189543 / 0.3) rgba(0, 0, 0, 0); scrollbar-width: thin; display: flex; min-height: 0px; flex: 1 1 0%; flex-direction: column; --thread-floating-panel-width: initial;"><div class="relative mx-auto flex min-h-0 w-full flex-1 flex-col" style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px; scrollbar-color: oklab(0.946017 0.0000430942 0.0000189543 / 0.3) rgba(0, 0, 0, 0); scrollbar-width: thin; position: relative; margin-inline: auto; display: flex; min-height: 0px; width: 827.993px; flex: 1 1 0%; flex-direction: column;"><div class="min-h-0 flex-1" style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px; scrollbar-color: oklab(0.946017 0.0000430942 0.0000189543 / 0.3) rgba(0, 0, 0, 0); scrollbar-width: thin; min-height: 0px; flex: 1 1 0%;"><div class="flex h-full min-h-0 flex-col" style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px; scrollbar-color: oklab(0.946017 0.0000430942 0.0000189543 / 0.3) rgba(0, 0, 0, 0); scrollbar-width: thin; display: flex; height: 994.159px; min-height: 0px; flex-direction: column;"><div data-request-input-activity-root="true" class="group/thread-scroll-layout [--thread-composer-disclaimer-visibility:initial] [--thread-content-x:initial] relative h-full flex-1" style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px; scrollbar-color: oklab(0.946017 0.0000430942 0.0000189543 / 0.3) rgba(0, 0, 0, 0); scrollbar-width: thin; position: relative; height: 994.159px; flex: 1 1 0%; --thread-composer-disclaimer-visibility: initial; --thread-content-x: initial;"><div data-mcp-app-scroll-host="true" data-app-action-timeline-scroll="" class="scrollContainer-fG6qEo thread-scroll-container peer/transcript overflow-x-hidden overflow-y-auto contain-pane-overscroll overscroll-y-contain browser:overscroll-y-auto [scroll-padding-bottom:var(--thread-scroll-padding-bottom,0px)] outline-none h-full electron:[scrollbar-gutter:stable_both-edges] [&amp;:has([data-thread-scroll-footer='true']:focus-within)]:[scroll-padding-bottom:0px] flex flex-col pt-(--thread-content-top-inset) [--thread-sticky-header-top:calc(var(--spacing)*8)] browser:[--thread-sticky-header-top:var(--thread-content-top-inset,0px)]" role="region" aria-label="Gespräch" tabindex="0" style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 32px 0px 0px; scrollbar-color: rgba(255, 255, 255, 0.15) rgba(0, 0, 0, 0); scrollbar-width: thin; overflow-anchor: none; display: flex; height: 994.159px; scroll-padding-bottom: 39.9844px; flex-direction: column; overflow: auto; overscroll-behavior: contain; --tw-outline-style: none; outline-style: none; --thread-sticky-header-top: calc(.25rem * 8); scrollbar-gutter: stable both-edges; --thread-scroll-padding-bottom: 39.984375px;"><div class="scrollColumn-uPFH6M [container-type:inline-size] flex min-h-full shrink-0 flex-col justify-start overflow-clip [container-name:thread-content] shiftWithTranscript-HwFV6s" style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px; scrollbar-color: oklab(0.946017 0.0000430942 0.0000189543 / 0.3) rgba(0, 0, 0, 0); scrollbar-width: thin; translate: none; --thread-wide-block-inline-shift: max(0px, calc(-1 * 0px)); container: thread-content / inline-size; display: flex; min-height: 100%; flex-shrink: 0; flex-direction: column; justify-content: flex-start; overflow: clip;"><div data-thread-user-message-navigation-content="true" class="relative flex flex-1 shrink-0 flex-col transcriptContent-l_FOQD [--thread-content-max-width:var(--thread-content-responsive-max-width,inherit)] [--thread-body-max-width:calc(var(--thread-content-max-width)+var(--thread-body-inline-padding,0px)*2)] mx-auto w-full max-w-(--thread-body-max-width) px-[var(--thread-body-inline-padding,var(--padding-toolbar))] pb-8 has-[[data-compact-status-slot-clearance]]:pb-0" data-mcp-app-portal-target="true" style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px 0px 32px; scrollbar-color: oklab(0.946017 0.0000430942 0.0000189543 / 0.3) rgba(0, 0, 0, 0); scrollbar-width: thin; --app-shell-content-fade-radius: initial; --app-shell-main-content-border-width: initial; --pane-inner-radius: initial; --thread-scroll-padding-bottom: 0px; --thread-composer-overlay-height: initial; --thread-composer-floating-controls-height: initial; --thread-composer-disclaimer-visibility: initial; position: relative; margin-inline: auto; display: flex; width: 100%; max-width: 680px; flex: 1 0 0%; flex-direction: column; padding-inline: 20px; --thread-body-max-width: calc(40rem + calc(.25rem * 5) * 2); --thread-content-max-width: 40rem;"><div data-chatgpt-conversation-selection-target="6b04f213-2b08-83ed-ad30-ebd07ba31fab" data-rail-chat-transcript="true" class="flex min-h-full flex-1 flex-col gap-1.5 pb-5" data-thread-find-target="conversation" style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px 0px 20px; scrollbar-color: oklab(0.946017 0.0000430942 0.0000189543 / 0.3) rgba(0, 0, 0, 0); scrollbar-width: thin; display: flex; min-height: 100%; flex: 1 1 0%; flex-direction: column; gap: 6px; transform: none;"><div class="relative shrink-0" style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px; scrollbar-color: oklab(0.946017 0.0000430942 0.0000189543 / 0.3) rgba(0, 0, 0, 0); scrollbar-width: thin; position: relative; flex-shrink: 0; height: 20993.8px;"><div class="flex flex-col" style="box-sizing: border-box; border: 0px solid; margin: 5398.46px 0px 0px; padding: 0px; scrollbar-color: oklab(0.946017 0.0000430942 0.0000189543 / 0.3) rgba(0, 0, 0, 0); scrollbar-width: thin; display: flex; flex-direction: column;"><div data-virtualized-turn="" class="" style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px; scrollbar-color: oklab(0.946017 0.0000430942 0.0000189543 / 0.3) rgba(0, 0, 0, 0); scrollbar-width: thin; height: 14760px; contain: size; overflow-y: clip;"><div class="[&amp;_[data-virtualized-turn-content]]:[content-visibility:visible]" data-turn-key="bc0bd285-66d6-49a3-adc5-07c3f8c8a8fc" style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px; scrollbar-color: oklab(0.946017 0.0000430942 0.0000189543 / 0.3) rgba(0, 0, 0, 0); scrollbar-width: thin;"><div data-content-search-turn-key="c36b16cc-b2a7-5433-91b0-00084346613c" style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px; scrollbar-color: oklab(0.946017 0.0000430942 0.0000189543 / 0.3) rgba(0, 0, 0, 0); scrollbar-width: thin; --thread-content-x: initial; --thread-wide-block-inline-shift: initial;"><div class="flex flex-col gap-1.5" style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px; scrollbar-color: oklab(0.946017 0.0000430942 0.0000189543 / 0.3) rgba(0, 0, 0, 0); scrollbar-width: thin; display: flex; flex-direction: column; gap: 6px;"><div class="group flex flex-col" data-talvt-turn-state="complete" style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px; scrollbar-color: oklab(0.946017 0.0000430942 0.0000189543 / 0.3) rgba(0, 0, 0, 0); scrollbar-width: thin; display: flex; flex-direction: column;"><div data-spacing="activity" class="flex flex-col stack-eQ550z gap-3 gap-y-[var(--chat-turn-gap,--spacing(3))] browser:[--chat-turn-gap:--spacing(1)]" style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px; scrollbar-color: oklab(0.946017 0.0000430942 0.0000189543 / 0.3) rgba(0, 0, 0, 0); scrollbar-width: thin; display: flex; flex-direction: column; gap: 4px 12px; --chat-turn-gap: .25rem;"><div class="group/user-message flex flex-col items-end gap-2" data-chatgpt-search-unit-key="c36b16cc-b2a7-5433-91b0-00084346613c:0:user" data-chatgpt-search-message-ids="bc0bd285-66d6-49a3-adc5-07c3f8c8a8fc" style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px; scrollbar-color: oklab(0.946017 0.0000430942 0.0000189543 / 0.3) rgba(0, 0, 0, 0); scrollbar-width: thin; display: flex; flex-direction: column; align-items: flex-end; gap: 8px;"><div class="w-full" data-content-search-unit-key="c36b16cc-b2a7-5433-91b0-00084346613c:0:user" style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px; scrollbar-color: oklab(0.946017 0.0000430942 0.0000189543 / 0.3) rgba(0, 0, 0, 0); scrollbar-width: thin; width: 639.988px;"><div class="group/user-message flex w-full flex-col gap-1 print:group-data-[print-formatting]/conversation-print:items-start items-end" style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px; scrollbar-color: oklab(0.946017 0.0000430942 0.0000189543 / 0.3) rgba(0, 0, 0, 0); scrollbar-width: thin; display: flex; width: 639.988px; flex-direction: column; align-items: flex-end; gap: 4px;"><div data-user-message-bubble="true" data-user-message-has-prompt="true" class="bg-user-message text-user-message min-w-0 max-w-(--user-chat-width) overflow-hidden break-words px-(--thread-content-margin) [&amp;_.contain-inline-size]:[contain:initial] bubble-vBnidZ py-2.5 rounded-2xl relative text-start" style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px; scrollbar-color: oklab(0.946017 0.0000430942 0.0000189543 / 0.3) rgba(0, 0, 0, 0); scrollbar-width: thin; --user-chat-width: 70%; --radius-2xl: calc(.25rem * 5.5); --thread-content-margin: calc(.25rem * 4); position: relative; max-width: 70%; min-width: 0px; overflow: hidden; border-radius: 22px; background-color: rgb(135, 62, 96); padding-inline: 16px; padding-block: 10px; text-align: start; overflow-wrap: break-word; color: rgb(254, 248, 251);"><div class="flex flex-col items-end gap-1" style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px; scrollbar-color: oklab(0.946017 0.0000430942 0.0000189543 / 0.3) rgba(0, 0, 0, 0); scrollbar-width: thin; display: flex; flex-direction: column; align-items: flex-end; gap: 4px;"><div class="relative w-full min-w-0 text-size-chat leading-relaxed" style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px; scrollbar-color: oklab(0.946017 0.0000430942 0.0000189543 / 0.3) rgba(0, 0, 0, 0); scrollbar-width: thin; position: relative; width: 415.986px; min-width: 0px; font-size: 16px; --tw-leading: 1.625; line-height: 1.625;"><div class="" data-search-result-target="" style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px; scrollbar-color: oklab(0.946017 0.0000430942 0.0000189543 / 0.3) rgba(0, 0, 0, 0); scrollbar-width: thin;"><div style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px; scrollbar-color: oklab(0.946017 0.0000430942 0.0000189543 / 0.3) rgba(0, 0, 0, 0); scrollbar-width: thin;"><div class="text-size-chat whitespace-pre-wrap" dir="auto" style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px; scrollbar-color: oklab(0.946017 0.0000430942 0.0000189543 / 0.3) rgba(0, 0, 0, 0); scrollbar-width: thin; font-size: 16px; white-space: pre-wrap;"></div></div></div></div></div></div><div class="flex flex-row-reverse items-center gap-1" style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px; scrollbar-color: oklab(0.946017 0.0000430942 0.0000189543 / 0.3) rgba(0, 0, 0, 0); scrollbar-width: thin; display: flex; flex-direction: row-reverse; align-items: center; gap: 4px;"><div class="flex items-center gap-0.5 browser:gap-0 opacity-(--actions-opacity) [--actions-opacity:0] focus-within:[--actions-opacity:1] has-[[aria-haspopup=menu][aria-expanded=true]]:[--actions-opacity:1] [@media(hover:none)]:[--actions-opacity:1] group-[:is(:hover,:focus-within)]/user-message:[--actions-opacity:1] turn-action-controls isolate mx-1" style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px; scrollbar-color: oklab(0.946017 0.0000430942 0.0000189543 / 0.3) rgba(0, 0, 0, 0); scrollbar-width: thin; isolation: isolate; margin-inline: 4px; display: flex; --icon-size: calc(.25rem * 5); min-height: 32px; gap: 0px; align-items: center; opacity: 0; --actions-opacity: 0;"><button type="button" class="no-drag cursor-interaction items-center select-none disabled:cursor-default aria-disabled:cursor-default focus:outline-hidden disabled:opacity-40 aria-disabled:opacity-40 focus-visible:ring-2 focus-visible:ring-ring focus-visible:ring-offset-0 whitespace-nowrap flex border gap-1 rounded-full electron:rounded-md text-tertiary not-disabled:not-aria-disabled:hover:bg-secondary-ghost-hover data-[state=open]:bg-secondary-ghost-hover border-transparent [[data-control-group]_&amp;]:not-disabled:not-aria-disabled:active:bg-secondary-ghost-active electron:p-1 button-icon flex items-center justify-center p-0.5" aria-label="Prompt teilen" data-state="closed" style="box-sizing: border-box; border: 1px solid rgba(0, 0, 0, 0); margin: 0px; padding: 0px; scrollbar-color: oklab(0.946017 0.0000430942 0.0000189543 / 0.3) rgba(0, 0, 0, 0); scrollbar-width: thin; font: inherit; letter-spacing: inherit; color: rgb(175, 175, 175); opacity: 1; background-color: rgba(0, 0, 0, 0); border-radius: 8px; appearance: button; touch-action: manipulation; text-transform: none; vertical-align: middle; cursor: pointer; display: flex; align-items: center; justify-content: center; gap: 4px; white-space: nowrap; user-select: none; app-region: no-drag; height: 32px; width: 32px;"><span class="LeadingSource-d79mNZ" aria-hidden="true" style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px; scrollbar-color: oklab(0.946017 0.0000430942 0.0000189543 / 0.3) rgba(0, 0, 0, 0); scrollbar-width: thin; display: contents;"></span></button></div></div></div></div></div><div class="block-BQZwFn" style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px; scrollbar-color: oklab(0.946017 0.0000430942 0.0000189543 / 0.3) rgba(0, 0, 0, 0); scrollbar-width: thin; display: contents;"><div data-content-search-unit-key="c36b16cc-b2a7-5433-91b0-00084346613c:2:assistant" data-chatgpt-search-unit-key="c36b16cc-b2a7-5433-91b0-00084346613c:2:assistant" data-chatgpt-search-message-ids="e00a5793-2816-4cbc-acbf-3b70c7a9e622 e00a5793-2816-4cbc-acbf-3b70c7a9e622" style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px; scrollbar-color: oklab(0.946017 0.0000430942 0.0000189543 / 0.3) rgba(0, 0, 0, 0); scrollbar-width: thin;"><h4 class="sr-only m-0 select-none print:not-sr-only print:mt-4 print:mb-2 print:text-xs print:leading-normal print:font-bold print:group-data-[print-formatting]/conversation-print:mt-6 print:group-data-[print-formatting]/conversation-print:font-normal print:group-data-[print-formatting]/conversation-print:text-secondary" data-conversation-role="assistant" tabindex="-1" style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px; scrollbar-color: oklab(0.946017 0.0000430942 0.0000189543 / 0.3) rgba(0, 0, 0, 0); scrollbar-width: thin; font-size: inherit; font-weight: inherit; clip-path: inset(50%); white-space: nowrap; width: 1px; height: 1px; position: absolute; overflow: hidden; user-select: none;"></h4><div class="" data-response-body="e00a5793-2816-4cbc-acbf-3b70c7a9e622" style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px; scrollbar-color: oklab(0.946017 0.0000430942 0.0000189543 / 0.3) rgba(0, 0, 0, 0); scrollbar-width: thin;"><div class="group flex min-w-0 flex-col" data-chatgpt-selection-conversation-id="6b04f213-2b08-83ed-ad30-ebd07ba31fab" data-chatgpt-selection-message-id="e00a5793-2816-4cbc-acbf-3b70c7a9e622" style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px; scrollbar-color: oklab(0.946017 0.0000430942 0.0000189543 / 0.3) rgba(0, 0, 0, 0); scrollbar-width: thin; display: flex; min-width: 0px; flex-direction: column;"><div data-selected-text-overlay-target="_r_u3_" dir="auto" data-markdown-text-style="assistant-message" class="MarkdownRoot-rZKhxa [&amp;&gt;*:first-child]:mt-0 [&amp;&gt;*:last-child]:mb-0 [&amp;&gt;*:last-child]:mb-0 [&amp;&gt;ol:first-child]:mt-0 [&amp;&gt;ul:first-child]:mt-0" style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px; scrollbar-color: oklab(0.946017 0.0000430942 0.0000189543 / 0.3) rgba(0, 0, 0, 0); scrollbar-width: thin; --markdown-line-height: calc(16px * 1.625); font-size: 16px; --markdown-host-font-size: 16px; --markdown-host-small-font-size: 14px; --markdown-font-size: 16px; --markdown-small-font-size: max(14px, calc(16px * .875)); --markdown-space: calc(16px / 4); --text-primary: currentColor; --border-medium: #ffffff33; --border-light: #ffffff0d; --main-surface-secondary: color-mix(in srgb, #0e0e0e 92%, transparent); color: rgb(237, 237, 237); line-height: 26px; overflow-wrap: anywhere; --markdown-link-color: currentColor;"><p class="Paragraph-kKnbIo" dir="auto" style="box-sizing: border-box; border: 0px solid; margin: 0px 0px 4px; padding: 0px; scrollbar-color: oklab(0.946017 0.0000430942 0.0000189543 / 0.3) rgba(0, 0, 0, 0); scrollbar-width: thin; font-family: -apple-system-body, ui-sans-serif, -apple-system, system-ui, &quot;Segoe UI&quot;, Helvetica, &quot;Apple Color Emoji&quot;, Arial, sans-serif, &quot;Segoe UI Emoji&quot;, &quot;Segoe UI Symbol&quot;; font-size: 16px; line-height: 26px; margin-inline: 0px;"><span style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px; scrollbar-color: oklab(0.946017 0.0000430942 0.0000189543 / 0.3) rgba(0, 0, 0, 0); scrollbar-width: thin;"></span><strong class="font-semibold" style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px; scrollbar-color: oklab(0.946017 0.0000430942 0.0000189543 / 0.3) rgba(0, 0, 0, 0); scrollbar-width: thin; font-weight: 600; --tw-font-weight: 600;"><span style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px; scrollbar-color: oklab(0.946017 0.0000430942 0.0000189543 / 0.3) rgba(0, 0, 0, 0); scrollbar-width: thin;"></span></strong><span style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px; scrollbar-color: oklab(0.946017 0.0000430942 0.0000189543 / 0.3) rgba(0, 0, 0, 0); scrollbar-width: thin;"></span></p><p class="Paragraph-kKnbIo" dir="auto" style="box-sizing: border-box; border: 0px solid; margin: 8px 0px 4px; padding: 0px; scrollbar-color: oklab(0.946017 0.0000430942 0.0000189543 / 0.3) rgba(0, 0, 0, 0); scrollbar-width: thin; font-family: -apple-system-body, ui-sans-serif, -apple-system, system-ui, &quot;Segoe UI&quot;, Helvetica, &quot;Apple Color Emoji&quot;, Arial, sans-serif, &quot;Segoe UI Emoji&quot;, &quot;Segoe UI Symbol&quot;; font-size: 16px; line-height: 26px; margin-block: 16px; margin-inline: 0px;"><span style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px; scrollbar-color: oklab(0.946017 0.0000430942 0.0000189543 / 0.3) rgba(0, 0, 0, 0); scrollbar-width: thin;"></span><strong class="font-semibold" style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px; scrollbar-color: oklab(0.946017 0.0000430942 0.0000189543 / 0.3) rgba(0, 0, 0, 0); scrollbar-width: thin; font-weight: 600; --tw-font-weight: 600;"><span style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px; scrollbar-color: oklab(0.946017 0.0000430942 0.0000189543 / 0.3) rgba(0, 0, 0, 0); scrollbar-width: thin;"></span></strong><span style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px; scrollbar-color: oklab(0.946017 0.0000430942 0.0000189543 / 0.3) rgba(0, 0, 0, 0); scrollbar-width: thin;"></span><span data-markdown-copy="inline-code" class="InlineCode-Cddi3Y InlineMarkdownIsolate-QWDV4W" dir="ltr" style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 1px 6px; scrollbar-color: oklab(0.946017 0.0000430942 0.0000189543 / 0.3) rgba(0, 0, 0, 0); scrollbar-width: thin; background: none 0% 0% / auto repeat scroll padding-box border-box color(srgb 0.965048 0.965048 0.965048 / 0.121176); border-radius: 6px; display: inline; -webkit-box-decoration-break: clone; box-decoration-break: clone; font-family: ui-monospace, SFMono-Regular, &quot;SF Mono&quot;, menlo, consolas, &quot;Liberation Mono&quot;, monospace; overflow-wrap: anywhere; word-break: break-word; font-size: 0.92em; unicode-bidi: isolate;"></span><span style="box-sizing: border-box; border: 0px solid; margin: 0px; padding: 0px; scrollbar-color: oklab(0.946017 0.0000430942 0.0000189543 / 0.3) rgba(0, 0, 0, 0); scrollbar-width: thin;"></span></p><div class="group/writing-block-surface relative isolate w-full min-w-0 overflow-clip rounded-[var(--oai-wb-radius)] [box-shadow:var(--oai-wb-shadow)] [color:var(--oai-wb-text-primary)] [contain:inline-size] [font-family:var(--oai-wb-font-sans)] frame-aD2tvA editorControls-fA0_fZ z-10 clear-both my-4 [--wb-surface-primary:color-mix(in_srgb,var(--color-surface-elevated-secondary)_86%,var(--color-surface))] [--wb-accent:var(--color-accent)] [--wb-interactive-background:var(--color-background-secondary-ghost-hover)] [--wb-on-accent:var(--color-text-on-accent)] [--wb-selection:var(--color-background-text-selection)] [--wb-font-size:var(--codex-chat-font-size,0.875rem)]" data-oai-writing-block-surface="" data-markdown-copy="rich-block" data-markdown-copy-text="# Backend – Combination

## 1. Ziel der Implementierung

Das Combination-Modul ermöglicht es Nutzern, bereits gespeicherte Kleidungsstücke zu Outfits zusammenzustellen und diese dauerhaft in einer Datenbank zu speichern.

Folgende Funktionen werden unterstützt:

- Kombination erstellen
- Alle Kombinationen eines Nutzers abrufen
- Einzelne Kombination abrufen
- Kombination bearbeiten
- Kombination löschen

Die Implementierung orientiert sich an der bestehenden Architektur des Item-Moduls.

## 2. Verwendete Technologien

| Technologie | Verwendung |
|---|---|
| Java | Programmiersprache des Backends |
| Spring Boot | Backend-Framework |
| Spring Data JPA | Datenbankzugriffe |
| Jakarta Persistence | Definition von Entities und Datenbankbeziehungen |
| Jakarta Validation | Validierung eingehender Daten |
| Hibernate | Abbildung von Java-Objekten auf Datenbanktabellen |
| PostgreSQL | Relationale Datenbank |
| Docker | Bereitstellung der Datenbank |
| REST | Kommunikation zwischen Frontend und Backend |
| JSON | Datenaustausch |
| PowerShell | Manuelle API-Tests |

## 3. Package-Struktur

Das Combination-Modul befindet sich unter:

`backend/src/main/java/com/example/backend/combination`

```text
combination/
├── dto/
│   ├── CombinationRequest.java
│   └── CombinationResponse.java
├── Combination.java
├── CombinationRepository.java
├── CombinationService.java
└── CombinationController.java
```

| Klasse | Verantwortlichkeit |
|---|---|
| Combination | Datenmodell |
| CombinationRepository | Datenbankzugriff |
| CombinationRequest | Eingehende Daten |
| CombinationResponse | Ausgehende Daten |
| CombinationService | Geschäftslogik |
| CombinationController | REST-Schnittstelle |

## 4. Architektur und Datenfluss

Das Backend verwendet eine Schichtenarchitektur. Jede Schicht besitzt eine eigene Verantwortlichkeit.

```mermaid
flowchart TD
    A[&quot;React / PowerShell&quot;] &lt;--&gt;|HTTP und JSON| B[&quot;Controller&quot;]
    B &lt;--&gt; C[&quot;Service&quot;]
    C &lt;--&gt; D[&quot;Repository&quot;]
    D &lt;--&gt;|JPA / Hibernate| E[(&quot;PostgreSQL&quot;)]
```

Der Controller empfängt HTTP-Anfragen und übergibt diese an den Service. Der Service überprüft und verarbeitet die Daten. Das Repository übernimmt die Datenbankzugriffe.

Durch diese Trennung werden die Verantwortlichkeiten übersichtlich gehalten und Änderungen erleichtert.

## 5. Entity – Combination.java

Die Entity definiert, welche Eigenschaften eine Kombination besitzt und wie diese in der Datenbank gespeichert werden.

### Attribute

| Attribut | Datentyp | Pflichtfeld |
|---|---|---|
| id | Long | Ja, automatisch generiert |
| name | String | Ja |
| description | String | Nein |
| occasion | Occasion | Nein |
| season | Season | Nein |
| owner | User | Ja |
| items | List&amp;lt;Item&amp;gt; | Mindestens ein Item gemäß Request-Validierung |

Die bereits vorhandenen Klassen `User`, `Item`, `Occasion` und `Season` werden wiederverwendet.

### JPA-Annotationen

| Annotation | Bedeutung |
|---|---|
| `@Entity` | Kennzeichnet eine persistierbare Klasse. |
| `@Table` | Definiert den Namen der Datenbanktabelle. |
| `@Id` | Kennzeichnet den Primärschlüssel. |
| `@GeneratedValue` | Ermöglicht die automatische ID-Generierung. |
| `@Column(nullable = false)` | Verbietet NULL-Werte in einer Datenbankspalte. |
| `@Column(length = 1000)` | Legt die maximale Spaltenlänge fest. |
| `@Enumerated(EnumType.STRING)` | Speichert Enum-Werte als Text. |
| `@ManyToOne` | Definiert eine Viele-zu-eins-Beziehung. |
| `@ManyToMany` | Definiert eine Viele-zu-viele-Beziehung. |
| `@JoinColumn` | Definiert eine Fremdschlüsselspalte. |
| `@JoinTable` | Definiert eine Verknüpfungstabelle. |



##  Datenbank und Beziehungen

### Entity-Relationship-Diagramm

```mermaid
erDiagram
    USERS ||--o{ COMBINATIONS : besitzt
    USERS ||--o{ ITEMS : besitzt
    COMBINATIONS ||--o{ COMBINATION_ITEMS : enthaelt
    ITEMS ||--o{ COMBINATION_ITEMS : referenziert

    USERS {
        bigint id PK
    }

    COMBINATIONS {
        bigint id PK
        string name
        string description
        string occasion
        string season
        bigint owner_id FK
    }

    ITEMS {
        bigint id PK
        string name
        bigint owner_id FK
    }

    COMBINATION_ITEMS {
        bigint combination_id FK
        bigint item_id FK
    }
```

### Many-to-One: Combination und User

Mehrere Kombinationen können einem Nutzer gehören. Eine Kombination besitzt jedoch genau einen Besitzer.

```java
@ManyToOne(fetch = FetchType.LAZY)
@JoinColumn(name = &quot;owner_id&quot;, nullable = false)
private User owner;
```

In der Datenbank wird die ID des Besitzers als Fremdschlüssel gespeichert, nicht das vollständige User-Objekt.

`FetchType.LAZY` ermöglicht das verzögerte Laden des zugehörigen Objekts.

### Many-to-Many: Combination und Item

Eine Kombination kann mehrere Kleidungsstücke enthalten. Gleichzeitig kann ein Kleidungsstück in mehreren Kombinationen verwendet werden.

```java
@ManyToMany
@JoinTable(
    name = &quot;combination_items&quot;,
    joinColumns = @JoinColumn(name = &quot;combination_id&quot;),
    inverseJoinColumns = @JoinColumn(name = &quot;item_id&quot;)
)
private List&lt;Item&gt; items = new ArrayList&lt;&gt;();
```

Hierfür wird die zusätzliche Tabelle `combination_items` verwendet.

### Beispiel: Tabelle combinations

| id | name | description | occasion | season | owner_id |
|---|---|---|---|---|---|
| 1 | Uni-Outfit | Alltagsoutfit | UNI | SUMMER | 1 |
| 2 | Party-Outfit | NULL | PARTY | SUMMER | 1 |

### Beispiel: Tabelle items

| id | name |
|---|---|
| 1 | T-Shirt |
| 2 | Jeans |
| 3 | Sneaker |

### Beispiel: Tabelle combination_items

| combination_id | item_id |
|---|---|
| 1 | 1 |
| 1 | 2 |
| 2 | 2 |
| 2 | 3 |

Die Jeans mit der ID 2 wird in beiden Kombinationen verwendet, ohne das Kleidungsstück doppelt speichern zu müssen.

## 7. Repository – CombinationRepository.java

Das Repository stellt den Zugriff auf die Datenbank bereit.

```java
public interface CombinationRepository
        extends JpaRepository&lt;Combination, Long&gt; {

    List&lt;Combination&gt; findByOwnerId(Long ownerId);
}
```

Durch die Erweiterung von `JpaRepository` stehen bereits grundlegende Datenbankoperationen zur Verfügung.

| Methode | Funktion |
|---|---|
| `save()` | Datensatz erstellen oder aktualisieren |
| `findById()` | Datensatz anhand seiner ID suchen |
| `findAll()` | Alle Datensätze abrufen |
| `delete()` | Datensatz löschen |
| `findByOwnerId()` | Kombinationen eines bestimmten Nutzers abrufen |

Spring Data JPA leitet die Datenbankabfrage für `findByOwnerId()` automatisch aus dem Methodennamen ab.

## 8. DTO – Data Transfer Object

DTOs definieren, welche Daten zwischen Client und Backend übertragen werden.

Die Entity beschreibt dagegen das interne Datenbankmodell.

### CombinationRequest.java

Der Request enthält die Daten, die das Frontend beim Erstellen oder Bearbeiten einer Kombination an das Backend sendet.

```json
{
    &quot;name&quot;: &quot;Uni-Outfit&quot;,
    &quot;description&quot;: &quot;Mein erstes Outfit&quot;,
    &quot;occasion&quot;: &quot;UNI&quot;,
    &quot;season&quot;: &quot;SUMMER&quot;,
    &quot;itemIds&quot;: [1, 2]
}
```

Es werden ausschließlich die IDs der Kleidungsstücke übergeben. Die vollständigen Item-Objekte werden später durch den Service aus der Datenbank geladen.

### Validierung

| Annotation | Bedeutung |
|---|---|
| `@NotBlank` | Der Name darf nicht fehlen oder leer sein. |
| `@Size(max = 1000)` | Die Beschreibung darf maximal 1000 Zeichen enthalten. |
| `@NotEmpty` | Die Liste der Item-IDs darf nicht fehlen oder leer sein. |

### CombinationResponse.java

Die Response definiert die Daten, die das Backend nach der Verarbeitung zurückgibt.

```json
{
    &quot;id&quot;: 2,
    &quot;name&quot;: &quot;Uni-Outfit&quot;,
    &quot;description&quot;: &quot;Mein erstes Outfit&quot;,
    &quot;occasion&quot;: &quot;UNI&quot;,
    &quot;season&quot;: &quot;SUMMER&quot;,
    &quot;ownerId&quot;: 1,
    &quot;itemIds&quot;: [1, 2]
}
```

Im Gegensatz zum Request enthält die Response zusätzlich die Kombinations-ID und die Besitzer-ID.

Beide DTOs werden als Java-`record` implementiert. Dadurch müssen keine eigenen Getter, Setter oder Konstruktoren für den Datentransfer geschrieben werden. Records stellen Zugriffsmethoden und einen Konstruktor automatisch bereit.

## 9. Service – CombinationService.java

Der Service enthält die Geschäftslogik des Combination-Moduls.

Er verwendet drei Repositories:

| Repository | Verwendung |
|---|---|
| CombinationRepository | Verwaltung der Kombinationen |
| ItemRepository | Abrufen vorhandener Kleidungsstücke |
| UserRepository | Abrufen des Besitzers |

Die Repositories werden über den Konstruktor durch Spring bereitgestellt. Dieses Prinzip wird als **Dependency Injection** bezeichnet.

### Create – Kombination erstellen

Methode: `createCombination()`

1. Besitzer anhand seiner ID suchen.
2. Kleidungsstücke anhand ihrer IDs abrufen.
3. Überprüfen, ob alle Kleidungsstücke existieren.
4. Überprüfen, ob die Kleidungsstücke dem angegebenen Besitzer gehören.
5. Neues Combination-Objekt erstellen.
6. Attribute mithilfe der Setter setzen.
7. Kombination mithilfe des Repositories speichern.
8. Gespeicherte Entity in ein Response-DTO umwandeln.

### Read – Kombinationen abrufen

Methoden:

- `getCombinationsByUser()`
- `getCombinationById()`

Die Kombinationen werden aus der Datenbank geladen und anschließend in Response-DTOs umgewandelt.

### Update – Kombination bearbeiten

Methode: `updateCombination()`

Eine bestehende Kombination wird anhand ihrer ID gesucht. Nach der Überprüfung der Besitzer-ID und der ausgewählten Items werden die Attribute aktualisiert und gespeichert.

Die bisherige Kombinations-ID bleibt erhalten.

### Delete – Kombination löschen

Methode: `deleteCombination()`

Die Kombination wird anhand ihrer ID gesucht. Nach der Überprüfung der Besitzer-ID wird sie gelöscht.

Die zugehörigen Kleidungsstücke bleiben weiterhin in der Datenbank gespeichert.

### Transaktionen

`@Transactional` sorgt dafür, dass die Datenbankoperationen innerhalb einer Transaktion ausgeführt werden. Bei entsprechenden Fehlern können Änderungen zurückgerollt werden.

Für reine Leseoperationen wird `@Transactional(readOnly = true)` verwendet.

### Mapping

Die private Methode `mapToResponse()` wandelt eine Combination-Entity in ein CombinationResponse-DTO um.

```java
combination.getItems()
        .stream()
        .map(Item::getId)
        .toList()
```

Damit wird aus einer Liste vollständiger Item-Objekte eine Liste ihrer IDs erzeugt.

## 10. Controller – CombinationController.java

Der Controller stellt die REST-Schnittstelle bereit. Er empfängt HTTP-Anfragen und delegiert deren Verarbeitung an den Service.

### Spring-Annotationen

| Annotation | Bedeutung |
|---|---|
| `@RestController` | Kennzeichnet einen REST-Controller. |
| `@RequestMapping` | Definiert den gemeinsamen URL-Pfad. |
| `@PostMapping` | Verarbeitet POST-Anfragen. |
| `@GetMapping` | Verarbeitet GET-Anfragen. |
| `@PutMapping` | Verarbeitet PUT-Anfragen. |
| `@DeleteMapping` | Verarbeitet DELETE-Anfragen. |
| `@RequestBody` | Liest den JSON-Request ein. |
| `@RequestParam` | Liest einen Query-Parameter aus der URL. |
| `@PathVariable` | Liest einen Wert aus dem URL-Pfad. |
| `@Valid` | Aktiviert die Request-Validierung. |
| `@ResponseStatus` | Definiert den HTTP-Statuscode. |

## 11. REST-Endpoints

Das Combination-Modul stellt fünf REST-Endpoints bereit.

Basis-URL: `http://localhost:8080/api/combinations`

| HTTP-Methode | Endpoint | CRUD | Erfolgsstatus |
|---|---|---|---|
| POST | `/api/combinations?ownerId=1` | Create | 201 |
| GET | `/api/combinations/user/1` | Read | 200 |
| GET | `/api/combinations/2` | Read | 200 |
| PUT | `/api/combinations/2?ownerId=1` | Update | 200 |
| DELETE | `/api/combinations/2?ownerId=1` | Delete | 204 |

Die verwendeten IDs dienen als Beispiele.

### Fehlerbehandlung

| HTTP-Status | Bedeutung | Anwendungsfall |
|---|---|---|
| 400 | Bad Request | Ungültige Item-IDs oder fehlerhafte Eingaben |
| 403 | Forbidden | Übergebene Besitzer-ID stimmt beim Bearbeiten oder Löschen nicht überein |
| 404 | Not Found | Nutzer oder Kombination existiert nicht |

## 12. Backend starten

Die folgenden Befehle werden unter Windows im Terminal ausgeführt.

### Datenbank starten

Im Hauptordner `modeapp`:

```powershell
docker compose -f infrastructure/docker/docker-compose.yml up -d
```

### Spring Boot starten

```powershell
cd backend
.\mvnw.cmd spring-boot:run
```

Das Backend ist anschließend unter `http://localhost:8080` erreichbar.

PostgreSQL ist über den Port 5433 erreichbar. Hibernate erstellt beziehungsweise aktualisiert die Datenbanktabellen über die Einstellung `ddl-auto: update`.

## 13. Manuelle API-Tests mit PowerShell

Für die API-Tests wird ein zweites Terminal verwendet, während das Backend im ersten Terminal weiterläuft.

Voraussetzung sind ein vorhandener Nutzer und mindestens ein zugehöriges Kleidungsstück.

In den folgenden Beispielen besitzt der Nutzer mit der ID 1 die Items mit den IDs 1 und 2.

### Create

```powershell
Invoke-RestMethod -Uri &quot;http://localhost:8080/api/combinations?ownerId=1&quot; `
-Method Post `
-ContentType &quot;application/json&quot; `
-Body '{&quot;name&quot;:&quot;Uni-Outfit&quot;,&quot;description&quot;:&quot;Mein erstes Outfit&quot;,&quot;occasion&quot;:&quot;UNI&quot;,&quot;season&quot;:&quot;SUMMER&quot;,&quot;itemIds&quot;:[1,2]}'
```

### Read – Alle Kombinationen

```powershell
Invoke-RestMethod -Uri &quot;http://localhost:8080/api/combinations/user/1&quot; -Method Get
```

### Read – Einzelne Kombination

```powershell
Invoke-RestMethod -Uri &quot;http://localhost:8080/api/combinations/2&quot; -Method Get
```

### Update

```powershell
Invoke-RestMethod -Uri &quot;http://localhost:8080/api/combinations/2?ownerId=1&quot; `
-Method Put `
-ContentType &quot;application/json&quot; `
-Body '{&quot;name&quot;:&quot;Sommer-Outfit&quot;,&quot;description&quot;:&quot;Bearbeitetes Outfit&quot;,&quot;occasion&quot;:&quot;UNI&quot;,&quot;season&quot;:&quot;SUMMER&quot;,&quot;itemIds&quot;:[1,2]}'
```

### Delete

```powershell
Invoke-RestMethod -Uri &quot;http://localhost:8080/api/combinations/2?ownerId=1&quot; -Method Delete
```

Nach erfolgreichem Löschen sollte ein erneuter GET-Aufruf dieser Kombination den Status 404 zurückgeben.

Die Kombinations-ID muss bei einer erneuten Testdurchführung gegebenenfalls angepasst werden.

