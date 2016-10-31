
* GetByCommand
* RunCommand
* ExecuteCommand

| Sync method                                | Async method                                    | 
|:-------------------------------------------|:------------------------------------------------|
|```T GetByCommand<T>(Func<SqlCommand, T>)```|```T GetByCommandAsync<T>(Func<SqlCommand, T>)```| 
|```void RunCommand(Action<SqlCommand>)```   |```void RunCommandAsync(Action<SqlCommand>)```   | 
|```int ExecuteCommand(Action<SqlCommand>)```|```int ExecuteCommandAsync(Action<SqlCommand>)```| 