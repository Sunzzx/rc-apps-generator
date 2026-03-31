# Apps Engine API Reference

## Complete API Surface for Rocket.Chat Apps Engine v1.42+

### 1. Accessors

#### IRead
```typescript
interface IRead {
  getRoomReader(): IRoomRead;
  getUserReader(): IUserRead;
  getMessageReader(): IMessageRead;
  getEnvironmentReader(): IEnvironmentRead;
  getLivechatReader(): ILivechatRead;
  getUploadReader(): IUploadRead;
}
```

#### IModify
```typescript
interface IModify {
  getCreator(): IModifyCreator;
  getUpdater(): IModifyUpdater;
  getExtender(): IModifyExtender;
  getDeleter(): IModifyDeleter;
  getNotifier(): INotifier;
  getScheduler(): ISchedulerModify;
  getUiController(): IUIController;
}
```

#### IPersistence
```typescript
interface IPersistence {
  create(data: object): Promise<string>;        // Returns record ID
  createWithAssociation(
    data: object,
    association: RocketChatAssociationRecord
  ): Promise<string>;
  update(id: string, data: object): Promise<string>;
  remove(id: string): Promise<object>;
  removeByAssociation(
    association: RocketChatAssociationRecord
  ): Promise<object[]>;
}
```

#### IHttp
```typescript
interface IHttp {
  get(url: string, options?: IHttpRequest): Promise<IHttpResponse>;
  post(url: string, options?: IHttpRequest): Promise<IHttpResponse>;
  put(url: string, options?: IHttpRequest): Promise<IHttpResponse>;
  del(url: string, options?: IHttpRequest): Promise<IHttpResponse>;
  patch(url: string, options?: IHttpRequest): Promise<IHttpResponse>;
}
```

### 2. Lifecycle Hooks

| Method | When Called |
|---|---|
| `constructor(info, logger, accessors)` | App instantiation |
| `initialize(configurationExtend, environmentRead)` | Before first enable |
| `onEnable(environmentRead, configurationModify)` | Each time App is enabled |
| `onDisable(configurationModify)` | Each time App is disabled |
| `onInstall(context, read, modify, http, persistence)` | First-time installation |
| `onUninstall(context, read, modify, http, persistence)` | Before removal |
| `onUpdate(context, read, modify, http, persistence)` | Version update |

### 3. Handler Quick Reference

| Handler | Trigger | Key Method |
|---|---|---|
| `IPreMessageSentHandler` | Before message sent | `executePreMessageSentPrevent(message, read, http, persistence)` |
| `IPostMessageSentHandler` | After message sent | `executePostMessageSent(message, read, http, persistence, modify)` |
| `ISlashCommand` | `/command` typed | `executor(context, read, modify, http, persis)` |
| `IApiEndpoint` | HTTP request received | `get/post/put/delete(request, endpoint, read, modify, http, persis)` |
| `IUIKitInteractionHandler` | UI Kit btn/modal | `executeViewSubmitHandler(context, read, http, persistence, modify)` |
| `ISchedulerExtend` | Cron/interval timer | `executeProcessor(jobContext, read, modify, http, persistence)` |

### 4. Settings

```typescript
// Register settings during initialize()
await configuration.settings.provideSetting({
  id: 'webhook_url',
  type: SettingType.STRING,
  packageValue: 'https://example.com/webhook',
  required: true,
  public: true,
  i18nLabel: 'Webhook URL',
  i18nDescription: 'The URL to forward messages to',
});

// Read settings at runtime
const webhookUrl = await read.getEnvironmentReader()
  .getSettings().getValueById('webhook_url');
```
