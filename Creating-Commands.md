Quick guide on how to create a simple `/tell <player> <message>` command.

```java
public final class TellCommand extends RootCommand {

    public TellCommand() {
        super("tell", List.of("w", "pm"), "example.command.tell", "/tell <player> <message>", "Sends private message to specified player.");
        //    name    aliases             permission              usage                       description
    }

    @Override
    public CompletionsProvider onTabComplete(final RootCommandContext context, final int index) throws CommandLogicException {
        return (index == 0) ? CompletionsProvider.of(Player.class) : CompletionsProvider.EMPTY;
    }

    @Override
    public void onCommand(final RootCommandContext context, final ArgumentQueue queue) throws CommandLogicException {
        // getting command executor as Player
        final Player sender = context.getExecutor().asPlayer();
        // getting arguments
        final Player target = queue.next(Player.class).asRequired();
        final String message = queue.next(String.class, StringArgument.GREEDY).asRequired();
        // sending messages
        sender.sendMessage("[You -> " + target.getName() + "]: " + message);
        target.sendMessage("[" + sender.getName() + " -> You]: " + message);
    }

}
```

Registering a command:
```java
// EXAMPLE 1 - Regular classes.
handler.registerCommand(new ExampleCommand(plugin));

// EXAMPLE 2 - Zero-arg-constructor classes can be optionally registered like that.
handler.registerCommand(ExampleCommand.class);
```