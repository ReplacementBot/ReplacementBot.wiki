# STILL WIP

***

ReplacementBot provides support for custom fetchers (custom replacements sources). Fetchers are written in [TypeScript](https://www.typescriptlang.org). After you complete [Bot Setup](https://github.com/MrBartusek/ReplacementBot/wiki/⚡️-How-to-Setup-Bot) you can start adding own module to the ReplacementBot!

## ReplacementBot Ecosystem
ReplacementBot replacements fetching ecosystem is quite powerful and easy to use.

### Loading Fetcher File

ReplacementBot won't load more that one fetcher at time. Bot get fetcher name from config file and load a file with that name from `src/fetchers`

### Communication with Fetcher

**initialization (optional)**
```ts
initialize?(config: any): Promise<void>
```
If you need to put any code that will run only once at bot setup you can put it here.

**fetching**
```ts
fetchReplacements(date: moment.Moment): Promise<ReplacementDay>
```
That function will be called every time when your fetcher needs to get replacements data and return it.

## Creating `HelloWorldFetcher`

```ts
export default class HelloWorldFetcher implements ReplacementsFetcher
{
    // Initialization function is not present because it is not needed here
    public fetchReplacements(date: moment.Moment): Promise<ReplacementDay>
    {
        const result = new ReplacementDay(fetchingTime, [ new Replacement(new Lesson(0), 'Hello World')]),
        return Promise.resolve(result)
    }
}
```