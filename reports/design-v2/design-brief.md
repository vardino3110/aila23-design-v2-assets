# AILA23 Design Brief V2 for Figma

Nguon: repo AILA23, snapshot ngay 2026-07-07. File nay chi chua metadata/sitemap/UI brief, khong chua secret, token, customer data, database dump hay raw API response.

Muc tieu: thiet ke lai toan bo he thong giao dien AILA theo Design System v2, lay Figma lam source of truth moi. Tu sau Codex/AI khi lam UI phai bam theo bo token, component, layout, interaction va screen blueprint v2 nay, khong tiep tuc tu duy theo module cu.

## AILA UI Design System v2 - Implementation Lock

Figma source of truth: https://figma.com/design/O17gZG6aRnFX4ymL6VAg6s

Tu ngay 2026-07-07, moi thay doi UI phai tuan theo Figma Design System v2 o link tren. Figma file nay la full source of truth cho component, pattern, shell, screen, states, responsive, onboarding, motion va accessibility. Khong tu thiet ke, khong dung style cu, khong phan doan mau/spacing ngoai token.

Repo chi luu lock, sitemap, token tom tat va workflow doc. Neu lam UI ma khong mo Figma, phai dung ban export/local snapshot tu Figma Design System v2; neu khong co snapshot thi khong duoc tu doan chi tiet visual.

Moi task UI phai mo dau bang rule nay:

> Lam theo Figma Design System v2 tai link da cung cap. Tham chieu dung trang pattern/component tuong ung truoc khi code.

### Trang Figma bat buoc tham chieu

1. Component Library: colors, typography, buttons, inputs, badges, cards, table, navigation.
2. Pattern Library: table + filter + panel, card grid, dashboard analytics, split panel, editor.
3. 01 App Shell: topbar 52px, sidebar expanded/collapsed, dropdowns.
4. States Library: empty state, skeleton loading, error 404/500/403, interaction states.
5. 03 Patterns - Advanced: multi-step wizard, approval gate, canvas editor, setup checklist.
6. 11 Screens - Settings: settings screens cu the.
7. Responsive Breakpoints: desktop 1440, laptop 1280, tablet 768, mobile 375.
8. Onboarding & Special Screens: command palette, notification center, onboarding/connect flows.
9. Motion & Accessibility: motion tokens, accessibility checklist, role/permission states, chart constraints.

### Design tokens bat buoc

```css
/* Dark theme - default */
--bg-page: #111827;
--bg-card: #141F2E;
--bg-surface: #1A2538;
--bg-sidebar: #0E1624;
--bg-topbar: #0D1524;
--accent: #3B82F6;
--text-primary: #F1F5F9;
--text-secondary: #94A3B8;
--text-muted: #64748B;
--border: rgba(255,255,255,0.06);
--success: #22C55E;
--warning: #F59E0B;
--danger: #EF4444;

/* Light theme */
--bg-page: #F8FAFC;
--bg-card: #FFFFFF;
--bg-sidebar: #F1F5F9;
--text-primary: #0F172A;
--text-secondary: #475569;
--border: rgba(0,0,0,0.08);
```

Font and icons:
- Font: Inter from Google Fonts.
- Icons: Lucide React.
- Border radius: 6px small, 8px card, 12px modal.
- Base unit: 4px.

Quy trinh khi lam man moi:
1. Xem sitemap trong `design-brief.md` de biet route/layout type.
2. Chon dung pattern tu Pattern Library.
3. Dung components tu Component Library.
4. Ap dung App Shell tu 01 App Shell.
5. Xu ly du states: loading, empty, error, locked, permission-required.
6. Support dark va light mode.
7. Bilingual-ready VI/EN, dung i18n keys, khong hardcode text.

Nghiem cam:
- Tu chon mau khong co trong token.
- Tu tao component moi khi da co component san.
- Dung style tu module cu cho UI moi hoac UI duoc redesign.
- Bo qua empty/error/locked/permission states.
- Mix tieng Viet va tieng Anh trong cung mot man.

Quy uoc route:
- Base app route: `/app/:workspaceSlug`
- Neu route dung query tab thi ghi ro `?tab=...`, `?ordersTab=...`, `?salesTab=...`
- Moi man hinh can desktop-first, responsive tablet/mobile, dark SaaS operator UI, bilingual-ready VI/EN, va co state: loading, empty, error, locked, permission-required, setup-required, approval-required.

## Design V2 Output Can Tao Trong Figma

- Foundations: color tokens, typography scale, spacing, radius, shadow/elevation, border, chart palette, status colors, density modes.
- Components: shell, topbar, sidebar, tabs, segmented control, metric card, table, data grid, filter bar, drawer, modal, wizard, form group, input, select, combobox, date picker, upload/dropzone, canvas toolbar, kanban/list, toast, badge, status pill, lock state, approval action card.
- Patterns: command/action gate, setup checklist, connection status, data health diagnostics, AI suggestion card, audit timeline, bulk action bar, inline edit row, drag/drop canvas, report dashboard, table/detail split view.
- Screen blueprints: Figma pages should mirror sitemap below. Moi section co overview, tab/sub-view, form/wizard, modals, empty/error/locked states.
- Screenshot package: use section 4 as manifest. Save screenshots under `reports/design-v2/screenshots/` and attach to Figma with exact filenames.

## 1. FULL SITEMAP

### Tong Quan

- [CEO Panel] `/app/:workspaceSlug/ceo`
  - [Dashboard]: executive dashboard tong hop KPI, canh bao, action cards, AI summary.
  - [Command Queue]: danh sach lenh/approval can xu ly.
  - [Company Snapshot]: cards ve doanh thu, marketing, van hanh, kho, tai chinh.

- [Mind Map] `/app/:workspaceSlug/ceo-mind-map`
  - [Workspace Brain Map]: mind map/canvas hien thi cau truc cong ty, module, du lieu, luong lenh.
  - [Node Detail]: drawer/modal chi tiet node, relationship, owner, status.

- [Ban tin 8h] `/app/:workspaceSlug/daily-news`
  - [Daily Brief]: dashboard/report dang feed gom tin noi bo, KPI, viec can lam.
  - [Brief Detail]: detail/report modal cho tung muc canh bao.

- [AILA Growth OS] `/app/:workspaceSlug/growth-os`
  - [Growth Dashboard]: dashboard tang truong, KPI, experiment, action plan.
  - [Experiment/Plan Detail]: table/detail cho campaign, owner, trang thai, next action.

- [Nao bo cong ty] `/app/:workspaceSlug/company-brain`
  - [Company Brain Library]: knowledge base/table, citation, source, approval state.
  - [Learning Drafts]: AI learning drafts can duyet truoc khi dua vao brain.
  - [Brain Settings]: setup/permission cho workspace CEO brain, khong tron voi Customer ChatAI.

### Marketing

- [Meta Growth Command Center] `/app/:workspaceSlug/marketing`
  - [Chien dich] `/app/:workspaceSlug/marketing/campaigns`: campaign manager table, campaign/adset/ad mapping, spend/revenue/ROAS, alerts.
  - [Noi dung] `/app/:workspaceSlug/marketing/content`: creative intelligence dashboard, content score, hooks, winners/losers.
  - [Xuat noi dung] `/app/:workspaceSlug/marketing/export`: creative factory/form, export queue, review state.
  - [Du lieu] `/app/:workspaceSlug/marketing/data`: tracking/data health dashboard, funnel bars, source cards, issue table.
  - [Hoi thoai] `/app/:workspaceSlug/marketing/conversations`: comment/inbox table, conversation triage, reply draft.
  - [Tap khach] `/app/:workspaceSlug/marketing/audiences`: audience funnel, segments, lookalike/retargeting views.
  - [San pham] `/app/:workspaceSlug/marketing/products`: product radar, SKU/content/catalog mapping.
  - [Growth Hub] `/app/:workspaceSlug/marketing/growth-hub`: command dashboard for Meta growth decisions.
  - [Content Engine] `/app/:workspaceSlug/marketing/content-engine`: content pipeline/table and AI suggestions.
  - [Catalog] `/app/:workspaceSlug/marketing/catalog`: catalog mapping, item health, coverage table.
  - [Ke hoach] `/app/:workspaceSlug/marketing/plan`: campaign plan board/wizard.
  - [Duyet & xuat] `/app/:workspaceSlug/marketing/approval`: action queue, approval cards, publish/export gating.
  - [Ledger] `/app/:workspaceSlug/marketing/ledger`: audit ledger/table of decisions/actions.
  - [Cai dat] `/app/:workspaceSlug/marketing/settings`: connection/settings forms, permissions, diagnostic states.

- [Facebook Auto Posting] `/app/:workspaceSlug/facebook-auto-posting`
  - [Publisher Dashboard]: queue/dashboard cho bai dang Facebook.
  - [Post Composer]: form tao bai, media, schedule, approval.
  - [History]: table lich su dang/xuat ban.

- [Ad Performance] `/app/:workspaceSlug/ad-performance`
  - [Performance Dashboard]: KPI/cards/chart/table cho ads performance.
  - [Campaign Detail]: drilldown theo campaign/adset/ad.

- [Google Ads Hub] `/app/:workspaceSlug/google-ads`
  - [Ads] `/app/:workspaceSlug/google-ads`: ads connection/setup, campaigns, keyword actions, diagnostics.
  - [GA4] `/app/:workspaceSlug/google-ads?tab=ga4`: analytics dashboard, event health, measurement setup.
  - [Merchant] `/app/:workspaceSlug/google-ads?tab=merchant`: merchant/product feed checklist, data issues, approvals.
  - [Search Console] `/app/:workspaceSlug/google-ads?tab=gsc`: search performance, queries/pages, GSC setup.

- [GA4 Analytics] `/app/:workspaceSlug/ga4-analytics`
  - [GA4 Dashboard]: analytics dashboard/event health.
  - [Setup/Connection]: guided setup, measurement ID/GTM/diagnostic states.

- [Google Merchant] `/app/:workspaceSlug/google-merchant`
  - [Merchant Dashboard]: product feed health, account connection, checklist.
  - [Product Issues]: table/filter/detail for Merchant issues.

- [Google Search Console] `/app/:workspaceSlug/google-search-console`
  - [GSC Dashboard]: query/page metrics, indexing, search diagnostics.
  - [Setup]: site connection and verification guide.

- [Map Marketing] `/app/:workspaceSlug/marketing-map`
  - [Marketing Map]: map/canvas view of channel plan and dependencies.
  - [Channel Detail]: drawer/modal chi tiet tung channel/action.

- [Email CRM] `/app/:workspaceSlug/email-crm`
  - [CRM Dashboard]: audience/contact/campaign overview.
  - [Campaigns]: table/list email campaigns.
  - [Composer]: form tao email sequence/campaign.
  - [Inbox/Events]: table events, opens/clicks/replies.

- [SEO & Noi dung] `/app/:workspaceSlug/seo`
  - [CEO] `/app/:workspaceSlug/seo?tab=ceo`: SEO executive dashboard and recommendations.
  - [Sources] `/app/:workspaceSlug/seo?tab=sources`: source/site list and connection state.
  - [Scan] `/app/:workspaceSlug/seo?tab=scan`: scan dashboard/form and crawl issues.
  - [Backlog] `/app/:workspaceSlug/seo?tab=backlog`: backlog table, priority, owner.
  - [Articles] `/app/:workspaceSlug/seo?tab=articles`: article table, editor modal, publish status.
  - [Publish] `/app/:workspaceSlug/seo?tab=publish`: publishing queue, approval gates.
  - [GEO] `/app/:workspaceSlug/seo?tab=geo`: geo/local SEO dashboard.
  - [Category] `/app/:workspaceSlug/seo?tab=category`: category/content mapping.
  - [Pipeline] `/app/:workspaceSlug/seo?tab=pipeline`: pipeline board/table.
  - [Reports] `/app/:workspaceSlug/seo?tab=reports`: report dashboard.
  - [Advanced] `/app/:workspaceSlug/seo?tab=advanced`: advanced setup wrapper.
  - [Advanced Keywords] `/app/:workspaceSlug/seo?tab=advanced&advanced=keywords`: keyword system table.
  - [Advanced Articles] `/app/:workspaceSlug/seo?tab=advanced&advanced=articles`: article settings/detail.
  - [Advanced Websites] `/app/:workspaceSlug/seo?tab=advanced&advanced=websites`: website connection management.
  - [Advanced Audit] `/app/:workspaceSlug/seo?tab=advanced&advanced=audit`: audit logs/issues.
  - [Advanced Framework] `/app/:workspaceSlug/seo?tab=advanced&advanced=framework`: SEO framework/config.
  - [Advanced Google System] `/app/:workspaceSlug/seo?tab=advanced&advanced=google-system`: Google integration/config state.

- [YouTube] `/app/:workspaceSlug/youtube-research`
  - [Research] `/app/:workspaceSlug/youtube-research`: research dashboard, channel/video/keyword data.
  - [Dang hang loat] `/app/:workspaceSlug/youtube-research?tab=publisher`: bulk publisher, channel registry, upload/schedule queue.
  - [Connections]: token vault/connection health, reconnect/upload/sync/revoke actions.
  - [Channel Profile]: form/drawer for niche, approval policy, channel metadata.

- [YouTube Bulk Publisher] `/app/:workspaceSlug/youtube-bulk-publisher`
  - [Bulk Upload Queue]: table/list upload jobs.
  - [Upload Form]: multi-file upload, metadata, schedule, approval.

- [TikTok Growth OS] `/app/:workspaceSlug/tiktok`
  - [Hom nay] `/app/:workspaceSlug/tiktok?tab=today`: daily dashboard, KPI, actions.
  - [Market Radar] `/app/:workspaceSlug/tiktok?tab=market`: market/product/content discovery.
  - [Shop] `/app/:workspaceSlug/tiktok?tab=shop`: shop/order/product summary.
  - [Publish] `/app/:workspaceSlug/tiktok?tab=publish`: publisher form/queue.
  - [Creators] `/app/:workspaceSlug/tiktok?tab=creators`: creator discovery/list/table.
  - [Affiliate] `/app/:workspaceSlug/tiktok?tab=affiliate`: affiliate dashboard and pipeline.
  - [AI Copilot] `/app/:workspaceSlug/tiktok?tab=copilot`: AI suggestions/action cards.
  - [Settings] `/app/:workspaceSlug/tiktok?tab=settings`: connection/setup/settings.

- [TikTok Publisher] `/app/:workspaceSlug/tiktok-publisher`
  - [Publisher Queue]: upload/publish queue.
  - [Video Composer]: form upload video, caption, product links, schedule, approval.

- [Zalo OA Publisher] `/app/:workspaceSlug/zalo-oa-publisher`
  - [Publisher]: composer/queue for Zalo OA posts.
  - [History]: publishing table and delivery state.

- [Website Builder] `/app/:workspaceSlug/website-builder`
  - [Setup] `/app/:workspaceSlug/website-builder?panel=setup`: setup wizard/checklist for domain, hosting, DNS, WordPress/admin, theme, SEO, commerce.
  - [Connect] `/app/:workspaceSlug/website-builder?panel=connect`: WordPress/Shopify connection forms and health cards.
  - [Migration] `/app/:workspaceSlug/website-builder?panel=migration`: migration workflow/checklist.
  - [System] `/app/:workspaceSlug/website-builder?panel=system`: system status/config dashboard.
  - [Storefront] `/app/:workspaceSlug/website-builder?panel=storefront`: storefront builder.
  - [Storefront Home] `/app/:workspaceSlug/website-builder?panel=storefront&page=home`: page builder form/canvas.
  - [Storefront Collection] `/app/:workspaceSlug/website-builder?panel=storefront&page=collection`: collection page builder.
  - [Storefront Product] `/app/:workspaceSlug/website-builder?panel=storefront&page=product`: product page builder.
  - [Storefront Checkout] `/app/:workspaceSlug/website-builder?panel=storefront&page=checkout`: checkout page builder.
  - [Storefront Stores] `/app/:workspaceSlug/website-builder?panel=storefront&page=stores`: store locator/page builder.
  - [Storefront Blog] `/app/:workspaceSlug/website-builder?panel=storefront&page=blog`: blog page builder.
  - [Landing] `/app/:workspaceSlug/website-builder?panel=landing`: landing page table/editor.
  - [Blog] `/app/:workspaceSlug/website-builder?panel=blog`: blog/article table/editor.
  - [Media] `/app/:workspaceSlug/website-builder?panel=media`: media library/upload form.
  - [Tracking] `/app/:workspaceSlug/website-builder?panel=tracking`: GA4/GTM/Meta Pixel form and checklist.
  - [WooCommerce] `/app/:workspaceSlug/website-builder?panel=woocommerce`: WooCommerce sync/settings.
  - [Existing Website WordPress] `/app/:workspaceSlug/website-builder?panel=connect&type=wordpress`: WordPress connection sub-view.
  - [Existing Website Shopify] `/app/:workspaceSlug/website-builder?panel=connect&type=shopify`: Shopify connection sub-view.
  - [Studio Build] `/app/:workspaceSlug/website-builder?studio=build`: visual builder/canvas.
  - [Studio Learn] `/app/:workspaceSlug/website-builder?studio=learn`: learning/source analysis panel.
  - [Studio Reference] `/app/:workspaceSlug/website-builder?studio=reference`: reference screenshots/brand input.
  - [Studio Trust] `/app/:workspaceSlug/website-builder?studio=trust`: QA/trust checklist.

- [UI Factory] `/app/:workspaceSlug/ui-factory`
  - [Preview]: internal design-system preview, not production source of truth.
  - [Component Registry]: component catalog/metadata.
  - [Blueprint Preview]: blueprint/layout preview.

- [UI Factory Lab] `/app/:workspaceSlug/ui-factory-lab`
  - [Visual Inspector]: internal lab for prop/token inspection.
  - [Blueprint Editor]: internal blueprint editing/QA.

- [LIVE AI] `/app/:workspaceSlug/live-ai`
  - [Live AI Dashboard]: monitor AI jobs/actions/status.
  - [Run Detail]: detail/logs for AI action/run.

### Content & Media

- [Thu vien media] `/app/:workspaceSlug/media`
  - [Media Library]: grid/table media assets, filters, upload states.
  - [Asset Detail]: drawer/modal with metadata, usage, permissions.

- [Luong tao Anh/video AI] `/app/:workspaceSlug/ai-image-designer`
  - [Tao anh-video AI] `/app/:workspaceSlug/ai-image-designer?tab=designer`: prompt/form, generations grid, result detail.
  - [Them logo ma SP] `/app/:workspaceSlug/ai-image-designer?tab=branding`: image layout editor/canvas, logo/SKU overlay.
  - [Tao voice AI] `/app/:workspaceSlug/ai-image-designer?tab=voice`: voice generation form/list.

- [AILA Retention Editor] `/app/:workspaceSlug/retention-editor`
  - [Studio] `/app/:workspaceSlug/retention-editor?tab=overview`: retention studio dashboard.
  - [Tao video] `/app/:workspaceSlug/retention-editor?tab=create`: video job wizard/form.
  - [Editor] `/app/:workspaceSlug/retention-editor?tab=editor`: editor workspace.
  - [Jobs] `/app/:workspaceSlug/retention-editor?tab=jobs`: job table/list.
  - [Runner] `/app/:workspaceSlug/retention-editor?tab=runner`: local runner/control panel.
  - [Safety] `/app/:workspaceSlug/retention-editor?tab=safety`: safety/compliance checklist.
  - [Job Render] `/app/:workspaceSlug/retention-editor?tab=jobs&jobTab=render`: render detail.
  - [Job QA] `/app/:workspaceSlug/retention-editor?tab=jobs&jobTab=qa`: QA detail.
  - [Job Visual] `/app/:workspaceSlug/retention-editor?tab=jobs&jobTab=visual`: visual review.
  - [Job Audit] `/app/:workspaceSlug/retention-editor?tab=jobs&jobTab=audit`: audit timeline.
  - [Job JSON] `/app/:workspaceSlug/retention-editor?tab=jobs&jobTab=job`: raw job/spec viewer.

### Thuong Mai Dien Tu

- [Ecommerce Command Center - Shopee] `/app/:workspaceSlug/ecommerce-shopee`
  - [Home] `/app/:workspaceSlug/ecommerce-shopee?tab=home`: marketplace dashboard.
  - [API] `/app/:workspaceSlug/ecommerce-shopee?tab=api`: connection/API setup.
  - [Market] `/app/:workspaceSlug/ecommerce-shopee?tab=market`: market research.
  - [Opportunities] `/app/:workspaceSlug/ecommerce-shopee?tab=opportunities`: opportunity table/cards.
  - [Campaigns] `/app/:workspaceSlug/ecommerce-shopee?tab=campaigns`: campaign wizard/list.
  - [Creators] `/app/:workspaceSlug/ecommerce-shopee?tab=creators`: creator list/outreach.
  - [Tracking] `/app/:workspaceSlug/ecommerce-shopee?tab=tracking`: tracking dashboard.
  - [Orders] `/app/:workspaceSlug/ecommerce-shopee?tab=orders`: order table/sync state.
  - [AI] `/app/:workspaceSlug/ecommerce-shopee?tab=ai`: AI insight/copilot cards.
  - [Settings] `/app/:workspaceSlug/ecommerce-shopee?tab=settings`: settings/connection.

- [Ecommerce Command Center - TikTok Shop] `/app/:workspaceSlug/ecommerce-tiktok`
  - [Dashboard] `/app/:workspaceSlug/ecommerce-tiktok?tab=dashboard`: shop dashboard.
  - [Products] `/app/:workspaceSlug/ecommerce-tiktok?tab=products`: product table.
  - [Orders] `/app/:workspaceSlug/ecommerce-tiktok?tab=orders`: order table.
  - [Inventory] `/app/:workspaceSlug/ecommerce-tiktok?tab=inventory`: inventory sync.
  - [Chat] `/app/:workspaceSlug/ecommerce-tiktok?tab=chat`: chat/messages.
  - [Vouchers] `/app/:workspaceSlug/ecommerce-tiktok?tab=vouchers`: voucher table/form.
  - [Growth] `/app/:workspaceSlug/ecommerce-tiktok?tab=growth`: growth dashboard.
  - [Profit] `/app/:workspaceSlug/ecommerce-tiktok?tab=profit`: profit dashboard.
  - [Market] `/app/:workspaceSlug/ecommerce-tiktok?tab=market`: market intelligence.
  - [Settings] `/app/:workspaceSlug/ecommerce-tiktok?tab=settings`: shop settings.

- [KOLdata & Creator] `/app/:workspaceSlug/ecommerce-creators`
  - [AILA Market Radar]: market dashboard.
  - [AI Insight Copilot]: AI insight/action cards.
  - [Tong quan nganh]: industry overview dashboard.
  - [Danh muc thi truong]: category analysis.
  - [Cua hang & thuong hieu]: shop/brand table.
  - [Nha sang tao]: creator table/detail.
  - [San pham]: product table.
  - [Video & Ads]: video/ad performance.
  - [Livestream]: livestream dashboard.
  - [Realtime Engine]: realtime monitor.
  - [Tong quan Creator]: creator overview.
  - [Blueprint du lieu]: data blueprint.
  - [Tim kiem Creator]: creator search form/results.
  - [Danh sach moi hang loat]: bulk invitation list.
  - [Chien dich moi hop tac]: collaboration campaign manager.
  - [Tin nhan & follow-up]: outreach messages/follow-up table.
  - [Gui mau hang loat]: sample shipping workflow.
  - [Pipeline hop tac]: partnership pipeline.
  - [Video/Live/Post Tracking]: content tracking dashboard.
  - [Hieu qua & loi nhuan]: performance/profit dashboard.
  - [Blacklist & Compliance]: blacklist/compliance table.

- [Ecommerce Generic] `/app/:workspaceSlug/ecommerce`
  - [Dashboard]: marketplace summary dashboard.
  - [Products]: product table.
  - [Orders]: order table.
  - [Inventory]: inventory table/sync.
  - [Chat]: customer chat table.
  - [Vouchers]: voucher table/form.
  - [Growth]: growth dashboard.
  - [Profit]: profit report.
  - [Market]: market intelligence.
  - [Settings]: marketplace settings.

### Ban Khoa Hoc Online Tu Dong

- [Trung tam khoa hoc] `/app/:workspaceSlug/ecommerce-online-courses`
  - [Academy] `/app/:workspaceSlug/ecommerce-online-courses?tab=academy`: academy dashboard.
  - [Overview] `/app/:workspaceSlug/ecommerce-online-courses?tab=overview`: commerce overview.
  - [Learning] `/app/:workspaceSlug/ecommerce-online-courses?tab=learning`: learning/student progress.
  - [Lessons] `/app/:workspaceSlug/ecommerce-online-courses?tab=lessons`: lesson table/editor.
  - [Courses] `/app/:workspaceSlug/ecommerce-online-courses?tab=courses`: course table/form.
  - [Students] `/app/:workspaceSlug/ecommerce-online-courses?tab=students`: student table/detail.
  - [Orders] `/app/:workspaceSlug/ecommerce-online-courses?tab=orders`: course order table.
  - [Advanced] `/app/:workspaceSlug/ecommerce-online-courses?tab=advanced`: advanced settings.
  - [Checkout] `/app/:workspaceSlug/ecommerce-online-courses?tab=checkout`: checkout/payment settings.
  - [Workspace] `/app/:workspaceSlug/ecommerce-online-courses?tab=workspace`: workspace/course business settings.

### Van Hanh

- [Bot & AI tu chat] `/app/:workspaceSlug/bot-settings`
  - [Hoi thoai] `/app/:workspaceSlug/bot-settings?tab=inbox`: conversation inbox/table.
  - [AI Agent] `/app/:workspaceSlug/bot-settings?tab=flow`: ReactFlow-style AI agent canvas.
  - [Luong bot] `/app/:workspaceSlug/bot-settings?tab=bot`: bot flow builder.
  - [Ket noi AI] `/app/:workspaceSlug/bot-settings?tab=ai`: AI provider/config.
  - [Rule & du lieu] `/app/:workspaceSlug/bot-settings?tab=rules`: rules/knowledge/data table.
  - [Do luong] `/app/:workspaceSlug/bot-settings?tab=metrics`: metrics dashboard.
  - [Goi AI] `/app/:workspaceSlug/bot-settings?tab=calls`: AI call logs/table.
  - [Ket noi page] `/app/:workspaceSlug/bot-settings?tab=pages`: page/channel connection.

- [Chat] `/app/:workspaceSlug/chat`
  - [Inbox]: customer conversation inbox.
  - [Conversation Detail]: split pane messages/customer profile/action card.

- [Camera AI Dashboard] `/app/:workspaceSlug/camera-dashboard`
  - [Camera Dashboard]: live/recording dashboard, camera cards, AI events.
  - [Camera Detail]: stream/detail/event list.
  - [Storage Setup]: workspace storage/provider setup-required state.

- [Zalo Commerce] `/app/:workspaceSlug/zalo-commerce`
  - [Setup] `/app/:workspaceSlug/zalo-commerce?tab=setup`: OA/mini app/setup checklist.
  - [Overview] `/app/:workspaceSlug/zalo-commerce?tab=overview`: commerce dashboard.
  - [Customers] `/app/:workspaceSlug/zalo-commerce?tab=customers`: customer table/detail.
  - [OA Consent] `/app/:workspaceSlug/zalo-commerce?tab=oa-consent`: consent table/status.
  - [Broadcast] `/app/:workspaceSlug/zalo-commerce?tab=broadcast`: broadcast composer/queue.
  - [Publisher] `/app/:workspaceSlug/zalo-commerce?tab=publisher`: post publisher.
  - [Vouchers] `/app/:workspaceSlug/zalo-commerce?tab=vouchers`: voucher table/form.
  - [Orders] `/app/:workspaceSlug/zalo-commerce?tab=orders`: order table.
  - [Affiliate] `/app/:workspaceSlug/zalo-commerce?tab=affiliate`: affiliate dashboard.
  - [Products] `/app/:workspaceSlug/zalo-commerce?tab=products`: product table.
  - [Loyalty] `/app/:workspaceSlug/zalo-commerce?tab=loyalty`: loyalty dashboard/form.
  - [Outbox] `/app/:workspaceSlug/zalo-commerce?tab=outbox`: message outbox/table.
  - [Reports] `/app/:workspaceSlug/zalo-commerce?tab=reports`: reports dashboard.
  - [Health] `/app/:workspaceSlug/zalo-commerce?tab=health`: diagnostic/connection health.

### Kho

- [Kho hang & San pham] `/app/:workspaceSlug/products`
  - [Ban do kho] `/app/:workspaceSlug/products?tab=warehouse3d`: 3D warehouse map, racks/equipment/product placement.
  - [San pham] `/app/:workspaceSlug/products?tab=catalog`: product catalog table/grid, create/edit/detail.
  - [Khuyen mai] `/app/:workspaceSlug/products?tab=promotions`: promotions table/form.
  - [Combo] `/app/:workspaceSlug/products?tab=combos`: combo/bundle builder.
  - [Kiem kho] `/app/:workspaceSlug/products?tab=stocktaking`: stocktaking workflow/table.
  - [Tai san] `/app/:workspaceSlug/products?tab=assets`: asset table/form.
  - [Nhap hang] `/app/:workspaceSlug/products?tab=purchase`: purchase/import workflow.
  - [Xuat hang] `/app/:workspaceSlug/products?tab=export`: export/fulfillment workflow.
  - [Hang loi] `/app/:workspaceSlug/products?tab=defects`: defects table/form.
  - [Hang van chuyen] `/app/:workspaceSlug/products?tab=carriers`: carrier integration/settings.

- [Store Transfer] `/app/:workspaceSlug/store-transfer`
  - [Transfer Dashboard]: stock transfer table/status.
  - [Transfer Form]: create transfer form, source/destination/store/SKU/qty.

- [Inventory Forecast] `/app/:workspaceSlug/inventory-forecast`
  - [Forecast Dashboard]: inventory prediction charts/table.
  - [Recommendation Detail]: SKU reorder suggestion/action card.

- [Cua hang ban le] `/app/:workspaceSlug/retail-store-3d`
  - [Retail Store 3D]: store/retail 3D layout and product placement.
  - [Fixture/Product Detail]: detail drawer for fixture/product.

- [Don hang] `/app/:workspaceSlug/orders`
  - [Orders] `/app/:workspaceSlug/orders?ordersTab=orders`: order table, filters, detail drawer.
  - [Customers] `/app/:workspaceSlug/orders?ordersTab=customers`: customer table/detail.
  - [Sales Orders] `/app/:workspaceSlug/orders?salesTab=orders`: sales/order view alias.
  - [Sales Customers] `/app/:workspaceSlug/orders?salesTab=customers`: sales/customer view alias.

- [Customers] `/app/:workspaceSlug/customers`
  - [Customer Table]: CRM/customer list.
  - [Customer Detail]: profile, orders, tags, notes.

### Tai Chinh & CFO AI

- [Tai chinh & CFO AI] `/app/:workspaceSlug/finance-cfo-ai`
  - [Tasks] `/app/:workspaceSlug/finance-cfo-ai?tab=tasks`: task/action queue.
  - [Entry] `/app/:workspaceSlug/finance-cfo-ai?tab=entry`: financial entry form/draft.
  - [Reconcile] `/app/:workspaceSlug/finance-cfo-ai?tab=reconcile`: reconciliation table/workflow.
  - [Modules] `/app/:workspaceSlug/finance-cfo-ai?tab=modules`: module health/config.
  - [Docs] `/app/:workspaceSlug/finance-cfo-ai?tab=docs`: docs/evidence table.
  - [Insight Summary] `/app/:workspaceSlug/finance-cfo-ai?view=summary`: insight card summary.
  - [Risk] `/app/:workspaceSlug/finance-cfo-ai?view=risk`: risk dashboard.
  - [Evidence] `/app/:workspaceSlug/finance-cfo-ai?view=evidence`: evidence/audit list.

- [Ke toan chi tiet] `/app/:workspaceSlug/accounting`
  - [Accounting Dashboard]: accounting KPI/report.
  - [Entries]: ledger/table entries.
  - [Documents]: accounting docs/evidence.

- [Cham cong & Luong] `/app/:workspaceSlug/attendance-payroll`
  - [Attendance]: attendance table.
  - [Payroll]: payroll table/run workflow.
  - [Employee Detail]: employee attendance/payroll detail.

### He Thong

- [Cai dat] `/app/:workspaceSlug/settings`
  - [Cau hinh] `/app/:workspaceSlug/settings?tab=config-home`: settings overview/config home.
  - [Workspace] `/app/:workspaceSlug/settings?tab=workspace`: company profile form.
  - [Thanh vien] `/app/:workspaceSlug/settings?tab=members`: members/invite/role table.
  - [Phong ban] `/app/:workspaceSlug/settings?tab=departments`: department form/list.
  - [AI Provider] `/app/:workspaceSlug/settings?tab=ai-provider`: AI provider configuration.
  - [Thong bao] `/app/:workspaceSlug/settings?tab=notifications`: notification toggles.
  - [Bao mat] `/app/:workspaceSlug/settings?tab=security`: security settings.
  - [Ket noi] `/app/:workspaceSlug/settings?tab=integrations`: connector settings.
  - [Cua hang] `/app/:workspaceSlug/settings?tab=stores`: retail/store settings.
  - [Don vi van chuyen] `/app/:workspaceSlug/settings?tab=shipping-carriers`: shipping carrier settings.
  - [Cham cong WiFi] `/app/:workspaceSlug/settings?tab=wifi-attendance`: WiFi attendance settings.
  - [Cau hinh kho] `/app/:workspaceSlug/settings?tab=warehouse-settings`: warehouse settings.
  - [Phan quyen] `/app/:workspaceSlug/settings?tab=permissions`: role/permission matrix.
  - [Webhooks] `/app/:workspaceSlug/settings?tab=webhooks`: webhook table/form.

- [Chuyen luong du lieu] `/app/:workspaceSlug/data-flow-migration`
  - [Migration Dashboard]: data-flow migration status.
  - [Mapping/Run]: mapping table and run/action state.

- [Tien ich mo rong] `/app/:workspaceSlug/extensions`
  - [Extension Catalog]: extension cards/list.
  - [Extension Detail]: setup/config modal.

- [Dao tao/SOP] `/app/:workspaceSlug/training`
  - [Training Library]: SOP/course content list.
  - [Training Detail]: document/lesson detail.

- [Blank Section] `/app/:workspaceSlug/blank-section`
  - [Placeholder]: blank/under-construction state, should be redesigned as proper empty/locked template.

### Legacy/Search Aliases Can Map Lai Hoac Loai Bo

- [Sales] `/app/:workspaceSlug/sales`: legacy alias for orders/sales.
- [Sales Online] `/app/:workspaceSlug/sales-online`: legacy ecommerce/order alias.
- [CRM] `/app/:workspaceSlug/crm`: legacy customer/CRM alias.
- [Inventory] `/app/:workspaceSlug/inventory`: legacy inventory alias.
- [Expenses] `/app/:workspaceSlug/expenses`: legacy finance alias.
- [Payroll] `/app/:workspaceSlug/payroll`: legacy payroll alias.
- [Affiliate] `/app/:workspaceSlug/affiliate`: legacy affiliate alias.

## 2. USER SETTINGS SCREENS

- [Cau hinh] `/app/:workspaceSlug/settings?tab=config-home`
  - Fields/options: overview cards, workspace health, setup progress, quick links to workspace, members, AI provider, integrations, permissions.

- [Workspace] `/app/:workspaceSlug/settings?tab=workspace`
  - Fields/options: `name` ten cong ty, `industry` nganh nghe, `businessModel` mo hinh kinh doanh, `employeeCount` so nhan su, `website`, `phone`, save button, validation/error/success state.

- [Thanh vien] `/app/:workspaceSlug/settings?tab=members`
  - Fields/options: invite role, allowed retail stores, primary store, invite link, member table, role select, store permission, remove member, disabled/permission states.

- [Phong ban] `/app/:workspaceSlug/settings?tab=departments`
  - Fields/options: department name, color, member assignment, create/edit/delete department, department list, owner/member count.

- [AI Provider] `/app/:workspaceSlug/settings?tab=ai-provider`
  - Fields/options: provider selection, model/feature status, connection/setup-required state, workspace-scoped configuration, safe secret input state without displaying secrets.

- [Thong bao] `/app/:workspaceSlug/settings?tab=notifications`
  - Fields/options: KPI low alert, SOP new alert, inventory alert, daily AI report, abnormal order alert, payroll due alert; toggle states on/off/disabled.

- [Bao mat] `/app/:workspaceSlug/settings?tab=security`
  - Fields/options: account/workspace security settings, permission notices, locked states, audit/security checklist.

- [Ket noi] `/app/:workspaceSlug/settings?tab=integrations`
  - Fields/options: Pancake/Poscake chat connector, purchase order URL setting, connection status, reconnect/disconnect/test buttons, setup-required state.

- [Cua hang] `/app/:workspaceSlug/settings?tab=stores`
  - Fields/options: store name/code/address/phone/status, create/edit/delete store, primary/default store, active/inactive filter.

- [Don vi van chuyen] `/app/:workspaceSlug/settings?tab=shipping-carriers`
  - Fields/options: carrier list, provider code, API connection status, default carrier, service mapping, create/edit/test connection.

- [Cham cong WiFi] `/app/:workspaceSlug/settings?tab=wifi-attendance`
  - Fields/options: WiFi SSID/BSSID/IP range, allowed location, attendance rules, check-in/out policy, device/location validation state.

- [Cau hinh kho] `/app/:workspaceSlug/settings?tab=warehouse-settings`
  - Fields/options: warehouse list/default, rack/zone settings, inventory policy, low stock threshold, stocktaking policy.

- [Phan quyen] `/app/:workspaceSlug/settings?tab=permissions`
  - Fields/options: role matrix, module permission toggles, action permissions, approval requirement, audit visibility, disabled roles.

- [Webhooks] `/app/:workspaceSlug/settings?tab=webhooks`
  - Fields/options: webhook URL, event type, secret/status indicator, retry policy, enabled toggle, test webhook, logs.

- [Topbar/Profile/Workspace Switcher] global shell
  - Fields/options: workspace switcher, current workspace/account, AI connection badge, balance/subscription entry, language/theme if enabled, user/profile menu, logout.

## 3. FORM & WIZARD FLOWS

- [Workspace profile form] 1 step
  - Step 1: name, industry, business model, employee count, website, phone.

- [Invite member form] 1 step
  - Step 1: role, allowed stores, primary store, generated invite link, copy/share action.

- [Department form] 1 step
  - Step 1: department name, color, assigned users.

- [AI provider setup] 2-3 steps
  - Step 1: choose provider/model capability.
  - Step 2: enter/connect credentials through safe secret field.
  - Step 3: test connection and save workspace-scoped config.

- [Store settings form] 1-2 steps
  - Step 1: store info, address, status.
  - Step 2: permission/default store mapping if needed.

- [Shipping carrier setup] 2 steps
  - Step 1: choose carrier/provider and service mapping.
  - Step 2: credentials/test connection/default carrier.

- [WiFi attendance setup] 2 steps
  - Step 1: define WiFi/location rules.
  - Step 2: test attendance device/location and save policy.

- [Warehouse settings form] 2 steps
  - Step 1: warehouse/zone/rack defaults.
  - Step 2: threshold/stocktaking/inventory policy.

- [Role permission matrix] 1 complex screen
  - Fields: role, module, action, approval required, audit access, locked reason.

- [Webhook form] 2 steps
  - Step 1: URL, events, enabled status.
  - Step 2: test payload, retry policy, logs.

- [Meta campaign plan wizard] 3-5 steps
  - Step 1: objective, budget, schedule, workspace/account.
  - Step 2: audience, product/SKU/catalog mapping.
  - Step 3: creative inputs, hook, offer, media.
  - Step 4: tracking readiness, UTM, catalog, pixel/CAPI.
  - Step 5: approval/export action card.

- [Meta creative factory/export form] 3 steps
  - Step 1: choose product/offer/template.
  - Step 2: generate/edit creative variants.
  - Step 3: review, export, approval state.

- [Meta comment/inbox reply draft] 2 steps
  - Step 1: select conversation/comment and context.
  - Step 2: AI reply draft, approval, send/queue.

- [Google measurement setup] 6-step guided setup
  - Step 1: connect Google account/property.
  - Step 2: GA4 measurement ID/GTM container.
  - Step 3: install snippet/check tracking.
  - Step 4: verify events/conversions.
  - Step 5: Merchant/GSC connection if relevant.
  - Step 6: diagnostic result and next actions.

- [Google Ads keyword/action approval] 2-3 steps
  - Step 1: select campaign/keyword/opportunity.
  - Step 2: review AI recommendation/bid/budget.
  - Step 3: approval action card and audit result.

- [YouTube channel connection/profile] 3 steps
  - Step 1: connect/reconnect channel.
  - Step 2: set niche, approval policy, metadata.
  - Step 3: sync/test/upload permission state.

- [YouTube bulk upload] 4 steps
  - Step 1: upload/select videos.
  - Step 2: title/description/tags/thumbnail.
  - Step 3: schedule/channel/visibility.
  - Step 4: review/approval/queue.

- [TikTok publish flow] 3-4 steps
  - Step 1: upload/select video.
  - Step 2: caption, hashtags, product links.
  - Step 3: schedule/target shop/channel.
  - Step 4: approval/publish queue.

- [Zalo setup] 3 steps
  - Step 1: connect OA/mini app.
  - Step 2: configure consent, products, customer sync.
  - Step 3: health check and activation.

- [Zalo broadcast/publisher] 3 steps
  - Step 1: choose audience/segment.
  - Step 2: compose message/post, media, voucher/product.
  - Step 3: schedule, approval, outbox.

- [Website setup wizard] 8 milestones
  - Step 1: domain.
  - Step 2: hosting.
  - Step 3: DNS.
  - Step 4: WordPress admin.
  - Step 5: connect.
  - Step 6: theme.
  - Step 7: SEO.
  - Step 8: commerce/complete.

- [Website general setup form] 1 step
  - Fields: site name, domain, mode, hosting target, registrar portal URL, hosting portal URL, DNS portal URL, registrar, WordPress admin path, admin email, WordPress admin username, admin note.

- [WordPress connection form] 2 steps
  - Step 1: website ID, name, URL, API URL, username.
  - Step 2: application password, Woo consumer key/secret, test connection.

- [Shopify connection form] 2 steps
  - Step 1: website ID, name, shop domain, storefront URL.
  - Step 2: admin access token, test connection.

- [Landing page editor] 2 steps
  - Step 1: title, slug, headline, subheadline, offer, CTA label, CTA URL, excerpt, status.
  - Step 2: sections builder/order and preview.

- [Blog/article editor] 2 steps
  - Step 1: title, slug, target keyword, meta description.
  - Step 2: content, status, publish queue.

- [Website media form] 1 step
  - Fields: image URL/upload, title, alt text.

- [Tracking form] 1 step
  - Fields: GA4 Measurement ID, GTM Container ID, Meta Pixel ID.

- [Storefront builder form] multi-section form
  - Sections: theme ID, page ID, brand name, site domain, logo URL, announcement, hero eyebrow/title/subtitle/offer, CTA, coupon, collection/product data, pricing, hero image.

- [Website studio drag/drop builder] complex canvas
  - Inputs: page, block/section library, drag/drop positions, selected node props, preview/QA state.

- [Product create/edit form] multi-section form
  - Sections: identity, SKU/barcode, category, price/cost, inventory, media, channel mapping, variants, SEO/content, status.

- [Bulk product action] 1 complex modal
  - Fields: selected products, action type, confirmation, affected fields, audit reason.

- [Combo/bundle builder] 2-3 steps
  - Step 1: combo name/status/price.
  - Step 2: choose SKUs/quantity.
  - Step 3: review margin/inventory impact.

- [Promotion form] 2 steps
  - Step 1: promotion name/type/time range.
  - Step 2: product/SKU scope, discount, conditions.

- [Stocktaking workflow] 3 steps
  - Step 1: choose warehouse/zone/SKU scope.
  - Step 2: count/import counts.
  - Step 3: discrepancy review and approval.

- [Purchase/import workflow] 3 steps
  - Step 1: supplier/items/quantity/cost.
  - Step 2: receive/check documents.
  - Step 3: update stock and audit.

- [Export/fulfillment workflow] 3 steps
  - Step 1: order/request/items.
  - Step 2: pick/pack/ship.
  - Step 3: confirm stock out and audit.

- [Warehouse 3D editor] complex canvas
  - Inputs: rack, equipment, product placement, drag/drop, selected object inspector, save layout.

- [Order form/detail] 2-3 panels
  - Panels: customer, items, payment/shipping, status/timeline, action cards.

- [Finance entry form] 2 steps
  - Step 1: event/transaction fields, date, amount, category, source.
  - Step 2: evidence/documents, AI draft, approval.

- [Bank transaction reconcile] 3 steps
  - Step 1: import/select bank transaction.
  - Step 2: match invoice/order/entry.
  - Step 3: reconcile/approve/audit.

- [SEO create article dialog] 2-3 steps
  - Step 1: title, target keyword, website.
  - Step 2: user context/brief, content settings.
  - Step 3: draft/review/publish queue.

- [SEO connect website dialog] 2 steps
  - Step 1: name, URL, API URL, username, site ID.
  - Step 2: API key/secret/refresh token, default category, default tags, test connection.

- [SEO settings/product type link dialogs] 1-2 steps
  - Fields: product type/category, keyword/content mapping, publish rules.

- [Retention create video job] 4-6 steps
  - Step 1: source assets/script.
  - Step 2: template/creative angle.
  - Step 3: captions/voice/media settings.
  - Step 4: render settings.
  - Step 5: QA/safety.
  - Step 6: export/publish approval.

- [Retention editor job review] complex detail
  - Tabs: render, QA, visual, audit, raw job/spec.

- [Shopee campaign wizard] 5 steps
  - Step 1: campaign objective.
  - Step 2: products/SKUs.
  - Step 3: audience/creator/channel.
  - Step 4: budget/schedule/tracking.
  - Step 5: review/approval.

- [Marketplace settings form] 2 steps
  - Step 1: account/shop connection.
  - Step 2: sync rules, inventory/order/product settings.

- [Creator outreach campaign] 4 steps
  - Step 1: select creators/filters.
  - Step 2: offer/script/sample product.
  - Step 3: message sequence/follow-up.
  - Step 4: approval/send queue.

- [Online course form] 3 steps
  - Step 1: course identity, title, price, status.
  - Step 2: lessons/modules/content.
  - Step 3: checkout/settings/publish.

- [Lesson form] 2 steps
  - Step 1: lesson title/type/content/media.
  - Step 2: order/visibility/access.

- [Course order form] 2 steps
  - Step 1: student/course/payment.
  - Step 2: status/access/audit.

- [Chat AI flow builder] complex canvas
  - Inputs: nodes, edges, triggers, tools, rules, knowledge source, preview/test.

- [Bot/channel connection form] 2-3 steps
  - Step 1: choose page/channel/provider.
  - Step 2: connect and verify permission.
  - Step 3: configure rules and handoff.

- [Camera storage setup] 2-3 steps
  - Step 1: choose storage/provider.
  - Step 2: connect bucket/account safely.
  - Step 3: test upload/event processing.

- [AI image/video designer] 3 steps
  - Step 1: prompt/product/brand input.
  - Step 2: generate variants and select result.
  - Step 3: edit/export/save to media.

- [Image branding editor] complex canvas
  - Inputs: base image, logo/SKU overlays, drag/resize/position, export.

## 4. SCREENSHOT TUNG MAN

Can tao folder screenshot:

```text
reports/design-v2/screenshots/
```

Dat ten file theo route/tab. Neu route co query, dung ten ngan gon khong dau, khong ky tu dac biet. Vi du: `/app/:workspaceSlug/marketing/data` -> `marketing-data.png`.

Ghi chu thuc thi:
- Can authenticated browser/workspace demo de chup day du. Khong dung customer data that trong screenshot; nen dung workspace seed/demo.
- Moi screenshot can cover desktop 1440px va neu co the them mobile 390px: `*-mobile.png`.
- Co script capture tu dong: `pnpm design:v2:screenshots -- --start-server --limit=50`. Output mac dinh o `outputs/design-v2/screenshots/` de tranh commit PNG vao Git. Dung `--out=reports/design-v2/screenshots` neu can dung dung folder report.
- Co the chup theo batch: `--filter=settings`, `--filter=marketing`, `--viewports=desktop,mobile`, `--base-url=https://aila23.com`, `--storage-state=/path/to/storage-state.json`.
- Cac screenshot san co co the dung tham chieu tam:
  - `docs/audit/meta-option-b-vps-migration-browser-qa-20260706/screenshots/`
  - `docs/audit/tiktok/screenshots/`
  - `reports/aila-ui-factory/screenshots/`

Screenshot manifest can co:

```text
ceo-dashboard.png
ceo-mind-map.png
daily-news.png
growth-os.png
company-brain-library.png
marketing-campaigns.png
marketing-content.png
marketing-export.png
marketing-data.png
marketing-conversations.png
marketing-audiences.png
marketing-products.png
marketing-growth-hub.png
marketing-content-engine.png
marketing-catalog.png
marketing-plan.png
marketing-approval.png
marketing-ledger.png
marketing-settings.png
facebook-auto-posting.png
ad-performance.png
google-ads-ads.png
google-ads-ga4.png
google-ads-merchant.png
google-ads-gsc.png
ga4-analytics.png
google-merchant.png
google-search-console.png
marketing-map.png
email-crm.png
seo-ceo.png
seo-sources.png
seo-scan.png
seo-backlog.png
seo-articles.png
seo-publish.png
seo-geo.png
seo-category.png
seo-pipeline.png
seo-reports.png
seo-advanced.png
seo-advanced-keywords.png
seo-advanced-articles.png
seo-advanced-websites.png
seo-advanced-audit.png
seo-advanced-framework.png
seo-advanced-google-system.png
youtube-research.png
youtube-publisher.png
youtube-connections.png
tiktok-today.png
tiktok-market.png
tiktok-shop.png
tiktok-publish.png
tiktok-creators.png
tiktok-affiliate.png
tiktok-copilot.png
tiktok-settings.png
zalo-oa-publisher.png
website-builder-setup.png
website-builder-connect.png
website-builder-migration.png
website-builder-system.png
website-builder-storefront-home.png
website-builder-storefront-collection.png
website-builder-storefront-product.png
website-builder-storefront-checkout.png
website-builder-storefront-stores.png
website-builder-storefront-blog.png
website-builder-landing.png
website-builder-blog.png
website-builder-media.png
website-builder-tracking.png
website-builder-woocommerce.png
website-builder-connect-wordpress.png
website-builder-connect-shopify.png
website-builder-studio-build.png
website-builder-studio-learn.png
website-builder-studio-reference.png
website-builder-studio-trust.png
ui-factory-preview.png
ui-factory-lab-inspector.png
live-ai.png
media-library.png
ai-image-designer-designer.png
ai-image-designer-branding.png
ai-image-designer-voice.png
retention-editor-overview.png
retention-editor-create.png
retention-editor-editor.png
retention-editor-jobs.png
retention-editor-runner.png
retention-editor-safety.png
retention-editor-job-render.png
retention-editor-job-qa.png
retention-editor-job-visual.png
retention-editor-job-audit.png
ecommerce-shopee-home.png
ecommerce-shopee-api.png
ecommerce-shopee-market.png
ecommerce-shopee-opportunities.png
ecommerce-shopee-campaigns.png
ecommerce-shopee-creators.png
ecommerce-shopee-tracking.png
ecommerce-shopee-orders.png
ecommerce-shopee-ai.png
ecommerce-shopee-settings.png
ecommerce-tiktok-dashboard.png
ecommerce-tiktok-products.png
ecommerce-tiktok-orders.png
ecommerce-tiktok-inventory.png
ecommerce-tiktok-chat.png
ecommerce-tiktok-vouchers.png
ecommerce-tiktok-growth.png
ecommerce-tiktok-profit.png
ecommerce-tiktok-market.png
ecommerce-tiktok-settings.png
ecommerce-creators-market-radar.png
ecommerce-creators-ai-copilot.png
ecommerce-creators-industry-overview.png
ecommerce-creators-category.png
ecommerce-creators-shops-brands.png
ecommerce-creators-creators.png
ecommerce-creators-products.png
ecommerce-creators-video-ads.png
ecommerce-creators-livestream.png
ecommerce-creators-realtime-engine.png
ecommerce-creators-blueprint.png
ecommerce-creators-search.png
ecommerce-creators-bulk-invite.png
ecommerce-creators-campaigns.png
ecommerce-creators-messages.png
ecommerce-creators-samples.png
ecommerce-creators-pipeline.png
ecommerce-creators-tracking.png
ecommerce-creators-performance-profit.png
ecommerce-creators-compliance.png
ecommerce-online-courses-academy.png
ecommerce-online-courses-overview.png
ecommerce-online-courses-learning.png
ecommerce-online-courses-lessons.png
ecommerce-online-courses-courses.png
ecommerce-online-courses-students.png
ecommerce-online-courses-orders.png
ecommerce-online-courses-advanced.png
ecommerce-online-courses-checkout.png
ecommerce-online-courses-workspace.png
bot-settings-inbox.png
bot-settings-flow.png
bot-settings-bot.png
bot-settings-ai.png
bot-settings-rules.png
bot-settings-metrics.png
bot-settings-calls.png
bot-settings-pages.png
chat-inbox.png
camera-dashboard.png
zalo-commerce-setup.png
zalo-commerce-overview.png
zalo-commerce-customers.png
zalo-commerce-oa-consent.png
zalo-commerce-broadcast.png
zalo-commerce-publisher.png
zalo-commerce-vouchers.png
zalo-commerce-orders.png
zalo-commerce-affiliate.png
zalo-commerce-products.png
zalo-commerce-loyalty.png
zalo-commerce-outbox.png
zalo-commerce-reports.png
zalo-commerce-health.png
products-warehouse3d.png
products-catalog.png
products-promotions.png
products-combos.png
products-stocktaking.png
products-assets.png
products-purchase.png
products-export.png
products-defects.png
products-carriers.png
store-transfer.png
inventory-forecast.png
retail-store-3d.png
orders-orders.png
orders-customers.png
customers.png
finance-cfo-ai-tasks.png
finance-cfo-ai-entry.png
finance-cfo-ai-reconcile.png
finance-cfo-ai-modules.png
finance-cfo-ai-docs.png
accounting.png
attendance-payroll.png
settings-config-home.png
settings-workspace.png
settings-members.png
settings-departments.png
settings-ai-provider.png
settings-notifications.png
settings-security.png
settings-integrations.png
settings-stores.png
settings-shipping-carriers.png
settings-wifi-attendance.png
settings-warehouse-settings.png
settings-permissions.png
settings-webhooks.png
data-flow-migration.png
extensions.png
training.png
blank-section.png
```

## 5. HIEN TAI CO GI DAC BIET

- Drag & drop 3D warehouse/store layouts: product/rack/equipment placement, selected object inspector, save layout, hover/active states.
- Website studio visual builder: drag/drop blocks, selected node inspector, multi-page storefront views, reference/learning/trust tabs, migration checklist.
- Chat AI automation canvas: ReactFlow-style nodes/edges, bot flow, triggers, AI tool/rule configuration, test/preview.
- Image branding editor: canvas/image overlay, drag/resize logo/SKU/text, export state.
- Retention editor: multi-step video job creation, local runner, render/QA/visual/audit/raw-spec tabs, safety gate.
- Product catalog: large table/grid, multi-select, bulk delete/update, variants, channel mapping, promotions, combo builder.
- Orders/customers: split table/detail, status actions, timeline, customer context, multi-channel order source.
- Finance/CFO: bank transaction reconcile, evidence docs, AI draft, approval/audit flow.
- SEO: article creation/publish queue, website connection, advanced system tabs, audit/report dashboards.
- Meta Growth Center: campaign table, creative intelligence, tracking diagnostics, funnel visualization, action queue, approval-only external actions, ledger/audit.
- Google measurement: guided setup, connection diagnostics, event verification, Merchant/GSC/GA4 health cards.
- YouTube: channel registry, token vault states, upload/sync/revoke actions, bulk publisher.
- TikTok/Shopee/KOLdata: marketplace intelligence dashboards, creator discovery/outreach, campaign wizard, compliance/blacklist.
- Zalo Commerce: consent, broadcast queue, vouchers, loyalty, outbox, health diagnostics.
- Settings: role permission matrix, workspace scoped AI provider, integrations with safe secret handling, notifications, webhook test/logs.
- Camera AI: live/recording cards, AI event stream, workspace storage setup-required state.
- Universal command model: external actions involving money, orders, ads, publishing, customer sends, inventory, or deletion must show permission/approval/audit/idempotency states.
- Tenant Brain boundary: CEO/company brain and Customer ChatAI must be visually and functionally separated; no global/workspace fallback ambiguity.
- Bilingual UI: all new screens must support Vietnamese and English without mixed-language leakage.
- Visual QA requirement: every production screen should have screenshot evidence against Figma v2 before being called done.

## Suggested Figma Page Structure

- `00 Foundations`
- `01 App Shell`
- `02 Components`
- `03 Patterns`
- `04 Screens - Overview`
- `05 Screens - Marketing`
- `06 Screens - Content Media`
- `07 Screens - Ecommerce`
- `08 Screens - Operations`
- `09 Screens - Warehouse Orders`
- `10 Screens - Finance`
- `11 Screens - Settings`
- `12 Responsive Mobile`
- `13 Screenshot References`
- `14 Design Lock / Implementation Notes`

## Implementation Lock For Codex After Figma V2

- New/big product UI must follow: approved Figma frame -> Design Lock -> AILA UI Factory tokens/components/recipes -> browser screenshot QA.
- Do not self-design production UI from old module styling or internal preview/lab pages.
- Small bug/text/spacing fixes on legacy screens can remain narrow, but any redesign must migrate to the v2 system.
- Every button/action in Figma should specify: enabled, disabled/locked reason, permission, approval requirement, audit/idempotency expectation.
