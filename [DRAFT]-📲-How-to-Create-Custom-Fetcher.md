ReplacementBot provides support for custom fetchers (custom replacements sources). Fetchers are written in [TypeScript](https://www.typescriptlang.org). After you complete [Bot Setup](https://github.com/MrBartusek/ReplacementBot/wiki/⚡️-How-to-Setup-Bot) you can start adding own module to the ReplacementBot!

# ReplacementBot Ecosystem ♻️
ReplacementBot replacements fetching ecosystem is quite powerful and easy to use.

## Loading Fetcher File

ReplacementBot won't load more that one fetcher at time. Bot get fetcher name from a config file and load a file with that name from `src/fetchers`

## Communication with Fetcher

**initialization (optional)**
```ts
initialize?(config: any): Promise<void>
```
If you need to put any code that will run only once at bot setup you can put it here.

**fetching**
```ts
fetchReplacements(date: moment.Moment): Promise<ReplacementDay>
```
That function will be called whenever your fetcher needs to get replacements data and return it.

# Creating `HelloWorldFetcher`

To teach you how to create fetcher we will make simple fetcher that won't fetch at all. It will always return the same result.

## **Step 1** Create a simple fetcher class

Create a `helloWorldFetcher.ts` the file inside `src/fetchers` and open it with your favourite IDE like [Visual Studio Code](https://code.visualstudio.com). Paste following code into it:
```ts
export default class HelloWorldFetcher implements ReplacementsFetcher
{
    public fetchReplacements(date: moment.Moment): Promise<ReplacementDay>
    {
        // Fetching goes here
    }
}
```

Well, it, of course, look complicated and overwhelming but, it is really simple. Let's recap what objects we are using here:

### `ReplacementsFetcher` interface

It's a simple interface that will make sure your fetcher is properly made. It contains 2 functions that are described in [Communication with Fetcher](#Communication-with-Fetcher)

### `date: moment.Moment` argument

[Moment.JS object](https://momentjs.com) for what time you should fetch replacements. If your source provides replacements only for current day you can do it by the following code:
```ts
if(date == moment())
{
    // return replacements
}
else
{
    // empty replacements
}
```

### `Promise<ReplacementDay>` result

Your fetching function shall return [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise) with ReplacementDay

## **Step 2** Add dummy fetching

Here we should do some async magic using [promises](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise) but for now, it may seem hard so you can use promises synchronously by returning `Promise.resolve` or `Promise.reject`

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

## **Step 3** Run It
Now you can create `config.json` in `config` with the following content. The bot will now use your code to fetch replacements

```json
{
  "fetcher":
  {
    "name": "helloWorldFetcher"
  }
}
```