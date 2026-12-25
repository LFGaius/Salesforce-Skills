# Native Salesforce Reports and Dashboards

Use this reference for native Salesforce report types, reports, dashboards, and their folders. Treat CRM Analytics, Tableau, and custom analytics applications as separate choices when the requirement calls for them.

Read [naming-conventions.md](naming-conventions.md) for identifiers, [security.md](security.md) for access design, and [testing-delivery.md](testing-delivery.md) for delivery checks relevant to the task.

## Define the question and measure

- Identify the audience, decision, expected action, business owner, and acceptance criteria.
- Define each metric before selecting a chart: counted entity, numerator, denominator, aggregation, exclusions, unit, and relevant business date.
- Specify the reporting period, fiscal/calendar basis, time zone, currency behavior, and treatment of null or missing values.
- Distinguish current state from historical movement. A current-state report does not establish what the data looked like at a previous date.
- For historical requirements, inspect existing history, trending, snapshots, or other retained data before promising a trend.
- Record definitions in the report/dashboard description or the project's reporting documentation.

## Choose the report type and data shape

- Inspect standard and existing custom report types first; add a custom report type for a needed relationship or field set.
- Verify primary object, related objects, exposed fields, relationship direction, and report type availability.
- Explain what one detail row represents before defining totals.
- Choose "with" versus "with or without" relationships deliberately; test parents with zero, one, and multiple related records. Check how child-field filters affect parents without children.
- Use cross filters for suitable existence/nonexistence questions; avoid adding child detail merely to test whether children exist.
- Check whether joins repeat parent records or parent amounts; reconcile counts and monetary totals against known records. See [Salesforce's report type relationship examples](https://admin.salesforce.com/blog/2017/ultimate-guide-report-types).
- Use stable identifiers for distinct-entity counts when supported. Distinct names are not necessarily distinct records.
- Unique count counts distinct field values, including null; check supported fields and widgets. It does not also correct repeated numeric amounts. See [unique count behavior](https://help.salesforce.com/s/articleView?id=reports_count_unique_values.htm&language=en_US&type=5).
- Use joined reports when separate blocks answer the question; verify dashboard and filtering support before choosing this format.
- Keep reusable custom report types focused, with clear descriptions and field layouts.

## Build and verify the report

- Choose tabular, summary, matrix, or joined format according to the detail and grouping required.
- Review default Show Me, date, status, ownership, and scope filters explicitly.
- Use precise filter logic and test inclusion/exclusion boundaries, blanks, and relative-date transitions.
- Use row-level formulas for individual records and summary formulas for groups or totals; confirm supported operations in the chosen report format.
- Specify zero-denominator and null behavior; verify whether a ratio of totals or an average of ratios is intended.
- Keep report-only buckets and calculations local when appropriate; centralize definitions that must stay consistent across multiple consumers.
- Include useful columns and groupings; use bounded date ranges and selective filters appropriate to the requirement. See [report performance guidance](https://help.salesforce.com/s/articleView?id=sf.improving_report_performance.htm&language=en_US&type=5).
- Run against representative data. Builder previews and successful metadata validation do not prove numerical correctness.
- Reconcile totals, subgroup totals, and several record-level examples against an independent trusted check.
- Preserve report API names and dependent dashboard references during routine edits.

## Build the dashboard

- Validate each source report before adding its widget.
- Give each widget one question, a clear title, appropriate units, and a documented source report.
- Prefer metric widgets for a single value, bars for category comparisons, lines for time series, and tables for actionable detail.
- Use gauges with meaningful targets and thresholds; use part-to-whole charts when categories form a clear whole.
- Keep category counts readable, sorting intentional, colors consistent, and meaning understandable without color alone.
- Arrange headline measures, supporting trends/breakdowns, and action lists in the order the audience uses them.
- Reuse source reports when metric definitions and filters align; avoid merging incompatible populations to reduce report count.
- Verify dashboard filter mappings for every widget, including automatically selected [equivalent fields](https://help.salesforce.com/s/articleView?id=analytics.dashboard_filters_equivalent_fields.htm&language=en_US&type=5).
- Test default, individual, combined, empty-result, and cleared filter states.
- Check drill-through behavior against the displayed measure and filter context.
- Verify readability and interaction on the audience's supported desktop/mobile surfaces.
- Confirm current widget, report-format, and filter compatibility for the org's edition and release; joined-report charts have filtering restrictions. See [dashboard construction guidance](https://help.salesforce.com/s/articleView?id=000391137&language=en_US&type=1).

## Access and execution context

- Treat folder visibility and underlying data visibility as separate concerns. See [report/dashboard access fundamentals](https://trailhead.salesforce.com/content/learn/modules/reports-dashboards-quick-look/learn-about-reports-and-dashboards).
- Grant folder access and editing rights according to the intended audience and maintainers.
- Verify report access with representative users, including relevant object, field, record, and report permissions.
- Choose a specified running user or viewer-based dynamic dashboard intentionally.
- A specified running user's access determines dashboard data; viewers can see information they cannot otherwise access. Do not select an administrator merely to eliminate missing-data errors. See [dashboard data visibility](https://help.salesforce.com/s/articleView?id=sf.dashboards_view_as_considerations.htm&language=en_US&type=5).
- Use a dynamic dashboard when each viewer should see their own permitted data; confirm license, edition, and feature compatibility.
- Test dashboard viewing and source-report drill-through separately because their execution contexts can differ.
- Review exports, subscription recipients, and emailed content as additional distribution paths.

## Freshness and operations

- Define expected freshness, refresh responsibility, acceptable runtime, and failure handling.
- Show or explain the dashboard's last refresh time; do not describe cached values as live data.
- Confirm subscription and scheduling support before promising automated delivery.
- Check [dashboard subscription limits](https://help.salesforce.com/s/articleView?id=analytics.rd_reports_dashboards_limits.htm&language=en_US&type=5) for the target release. Dynamic dashboards do not support subscriptions, and subscription emails omit dashboard filters.
- Check every source report before relying on a subscription for freshness. If any source uses a unique count or a field-to-field filter, the subscription does not refresh the dashboard. Verify the refresh timestamp on a scheduled run.
- Measure source-report runtime when dashboard refresh is slow; optimize the source and remove unnecessary work.
- Confirm existing subscriptions and dependencies before replacing or retiring reports.

## Delivery and acceptance

- Track custom report types, reports, dashboards, and applicable ReportFolder/DashboardFolder metadata in source control.
- Include or verify dependencies: objects, fields, report types, source reports, folders, permissions, and relevant feature settings.
- Preserve folder-qualified component references and inspect running-user references for target-org compatibility. See [folder-qualified metadata examples](https://help.salesforce.com/s/articleView?id=sf.bulk_move_reports_dashboards.htm&language=en_US).
- Check [metadata coverage](https://developer.salesforce.com/docs/success/metadata-coverage-report/references) for the project's API version; do not assume every UI setting or subscription moves with deployment.
- Validate deployment, then run the reports and refresh the dashboard in the target environment when authorized.
- Verify totals, filters, widget rendering, folder sharing, running-user behavior, and representative viewer access.
- Report which checks ran. Without org access, identify numerical, visual, security, and runtime checks as unverified.
