#monitoring #grafana

:information_source: _Only relevant if you use Grafana_, our tool for dashboards, logs and alerts about how our apps are running. If you don’t use it, you can skip this message. Nothing changes for you.


:white_check_mark: _Test Grafana has moved to the new v1 cluster n 27-Nov_
The move was agreed with the impacted teams before we went ahead.
• New address: <https://monitoring-eu-dev-v1.example.com>
• The old address <http://monitoring-test.example.com|monitoring-test.example.com> still works and forwards you, so bookmarks and shared dashboard links are fine.
• Dashboards, alerts, users and history came across. Nothing was lost.
• API tokens, service accounts and scripts keep working on either address.
• Apps sending logs, metrics and traces need no changes. The old *-test endpoints are still accepted.
:point_right: If something looks off, reply in thread.

:calendar: _Prod Grafana moves next: Fri 4 Dec_
• <http://monitoring.example.com|monitoring.example.com> will be _down for about 1–2 hours_ during the move.
• No data loss. Telemetry sent during the window is buffered or retried, and some recent data may show up a little late.
• No action is expected from you. Same login, same dashboards, and links keep working.
:raising_hand: _Think you’re impacted?_ (e.g. alerts you rely on during that window, a release or demo, or integrations calling the Grafana API) Reply in thread _by Wed 2 Dec_ so we can plan around it.
