### Use Case Diagram
![image](https://github.com/WordWiseProject/WordWise/assets/103312026/083a6451-8018-48de-8e37-a3e16647aa39)
### Casual Use Case
<table>
<tr>
    <td colspan=2>Log in</td>
</tr>
<tr>
    <td>User Case ID:</td>
    <td>WW01</td>
</tr>
</tr>
    <td>Actor</td>
    <td>User, Google OAuth</td>
</tr>
<tr>
    <td colspan=2>Description User will add a new word to a new WordDeck</td>
</tr>
<tr>
    <td colspan=2>Basic Flow</td>
</tr>
<tr>
<td colspan=2>
1. User clicks on the login button<br>
2. System display login form (Template from  Google)<br>
3. User clicks the email which wants to Log in<br>
4. System connect to Google OAuth<br>
5. Database confirm<br>
6. System Display message<br>
</td>
<tr>
</table>





<table>
<tr>
    <td colspan=2>Add a word to new WordDeck</td>
</tr>
<tr>
    <td>User Case ID:</td>
    <td>WW02</td>
</tr>
</tr>
    <td>Actor</td>
    <td>User, WordDeck representative</td>
</tr>
<tr>
    <td colspan=2>Description User will add a new word to a new WordDeck </td>
</tr>
<tr>
    <td colspan=2>Basic Flow</td>
</tr>
<tr>
<td colspan=2>
1. User clicks login on the home page <br>
2. System shows user’s WordDeck page<br>
3. User clocks create new WordDeck page<br>
4. User names a WordDeck page<br>
5. User clicks to create a new WordDeck button<br>
6. System shows empty WordDeck <br>
7. User clicks to add new word<br>
8. System shows a page for adding word<br>
9. User adds Word, and description of that word<br>
10. User clicks add new word button<br>
11. System shows a WordDeck with one new word<br>
</td>
<tr>
</table>

<table>

### Fully Dressed Use Case

<table>
    <tr>
        <td colspan="2">Create WordDeck, and add a word to new WordDeck </td>
    </tr>
    <tr>
        <td>Stakeholders</td>
        <td>User, WORDAPI</td>
    </tr>
    <tr>
        <td>Precondition</td>
        <td>User must be logged in</td>
    </tr>
    <tr>
        <td>Success Guarantee</td>
        <td>Definition of a new word must be existed</td>
    </tr>
    <tr>
        <td colspan="2">Main Success Scenario</td>
    </tr>
    <tr>
        <td colspan="2">
            1. The user clicks to create a new WordDeck.<br>
            2. System shows create a new WordDeck page.<br>
            3. User puts in name and description of WordDeck.<br>
            4. System creates a new WordDeck.<br>
            5. System shows a new empty WordDeck.<br>
            6. User clicks to add a new word.<br>
            7. System shows a page for adding words.<br>
            8. User put in a wanted word.<br>
            9. System fetches word information from WORDAPI.
            10. System shows a list of definitions of that word.<br>
            11. User selects a wanted definition and click add.<br>
            12. System add it to user's WordDeck.<br>
            13. System shows user's WordDeck with a newly added word.<br>
        </td>
    </tr>
    <tr>
        <td colspan="2">Extension</td>
    </tr>
    <tr>
        <td colspan="2">
            * Word Does not exist: If the word does not exist, system report back to
            user that word does not exist, and user must input a new word<br>
            * User is not logged in: System redirect user to the login page.
        </td>
    </tr>
    <tr>
        <td colspan="2">Special requirements</td>
    </tr>
    <tr>
        <td>
            Functionality
        </td>
        <td>
            WORDAPI must be able to respond to the request.
        </td>
    </tr>
    <tr>
        <td>
            Usability
        </td>
        <td>
            Create a new WordDeck, and add a new word button should be able to see clearly.
        </td>
    </tr>
    <tr>
        <td>
            Reliability
        </td>
        <td>
            WORDAPI is must be able to receive requests at all time.
        </td>
    </tr>
    <tr>
        <td>
            Performance
        </td>
        <td>
            The system should be able to handle a growing number of users a significant degradation in performance.
        </td>
    </tr>
    <tr>
        <td>
            Supportability
        </td>
        <td>
            Regularly update and maintain the system, if any issues are found.
        </td>
    </tr>

</table>