# Timing

## Sleep

This static method allows you to wait a certain amount of time with the async/await method.

> Example
>
> ```ts
> //doSomething...
> await Timing.Wait(1000);
> //continue...
> ```

## CancellationWork

This static method allows a job to be done only once, within a period of time you specify. For example, you produce a console output every time a character is entered into the input box. But you want to produce results when the user is no longer entering data for a second. You can use `CancellationWork` for this and similar operations.

> Example
>
> ```ts
> const work = () => {
> console.log("Hello.");
> };
> Timing.CancellationWork(work,1000);
> Timing.CancellationWork(work,1000);
> Timing.CancellationWork(work,1000);
> Timing.CancellationWork(work,1000);
> Timing.CancellationWork(work,1000);
> /**
>   Output : Hello.
>   One time.
> */
> ```
