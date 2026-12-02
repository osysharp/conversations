# Osysharp.Conversations.Sms — changes

## 1.0.0
- Grouped into classes (`osy restructure`). Calls move:
  - `ReceiveSms(…)` → `SmsConversationChannel.Receive(…)`
  - `SmsDeliveryReport(…)` → `SmsConversationChannel.ReportDelivery(…)`
- Published tools, actions and actors keep their names: what calls them by name is unchanged.
- A project moves when it bumps the kit: `use Osysharp.Conversations.Sms@1;`, then the calls above.
