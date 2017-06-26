Look here for a working example of a Roboscript: [example 1](https://github.com/Cromewell/Robot/blob/master/out/artifacts/Robot_jar/test.txt)   [example mouse 2](https://github.com/Cromewell/Robot/blob/master/out/artifacts/Robot_jar/mouseTest.txt)


| Command | Description |
| --- | --- |
| **gui** | Presses windows key |
| **enter** | Presses enter key |
| **ctrl** | Presses ctrl key |
| **alt** | Presses alt key |
| **shift** | Presses shift key |
| **space** | Presses enter key |
| **right** | Presses right arrow key |
| **up** | Presses up arrow key |
| **left** | Presses left arrow key |
| **down** | Presses down arrow key |
| **esc** | Presses escape key |
| **tab** | Presses tab key |
| **string** _a string_ | The following keys will be pressed (here: a string) |
| **stringN** _a string_ | The following keys will be pressed and a new line added at the end (here: a string) |
| **delay** _100_ | Waits for a specified amount of millis (here: 100ms) |
| **mouse** _100 200_ | Sets the mouse position to a given x and y  (here: x=100, y=200) |
| **mouseD** _100 200_ | Drags the mouse from the current location to the new one (here: x=100, y=200) |
| **clicker** _1000 50_| Clicks the left mouse button a given amount in a specified delay (here: 1000 times and 50ms delay afgter each click |

<style>
table:nth-of-type(1) {
    display:table;
    width:100%;
}
table:nth-of-type(1) th:nth-of-type(2) {
    width:10%;
}
</style>