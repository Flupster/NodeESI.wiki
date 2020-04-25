When dealing with multiple page requests you can use the built in getPages helper function

```JS
 //Get initial request
  const response = await Esi("universe/types");

  //pass initial request into Esi.getPages
  const responses = await Esi.getPages(response);

  //requests becomes an array of responses, merge data properties
  const data = [].concat(...responses.map(r => r.data));

  /*
   * OR you could use promise.then with await
   */

  const responses = await Esi("universe/types").then(Esi.getPages);
  const data = [].concat(...responses.map(r => r.data));

  /*
   * OR just use promise.then
   */

  Esi("universe/types")
    .then(Esi.getPages)
    .then(responses => {
      const data = [].concat(...responses.map(r => r.data));
    });
```