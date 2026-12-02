# Osysharp.Conversations.Mail — changes

## 1.0.0
- Grouped into classes (`osy restructure`). Calls move:
  - `AddressOf(…)` → `MailConversationChannel.AddressOf(…)`
  - `ConversationTokenIn(…)` → `MailConversationChannel.ConversationTokenIn(…)`
  - `IsAutomaticReply(…)` → `MailConversationChannel.IsAutomaticReply(…)`
  - `IsBounce(…)` → `MailConversationChannel.IsBounce(…)`
  - `NameOf(…)` → `MailConversationChannel.NameOf(…)`
  - `PlusAddressed(…)` → `MailConversationChannel.PlusAddressed(…)`
  - `ReceiveMail(…)` → `MailConversationChannel.ReceiveMail(…)`
  - `WithoutPlus(…)` → `MailConversationChannel.WithoutPlus(…)`
- `PlainOf(…)` is removed: nothing called it (Conversations' `SplitReply` reads a mail that has only an HTML part).
- Published tools, actions and actors keep their names: what calls them by name is unchanged.
- A project moves when it bumps the kit: `use Osysharp.Conversations.Mail@1;`, then the calls above.
