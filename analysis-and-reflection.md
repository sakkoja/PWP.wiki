# Important information for final deadline

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
In this section we would like that you reflect about the work you have done during the course.
<h3>SECTION GOALS:</h3>
<ul>
	<li>Reflect about own learning</li>
	<li>Feedback on course instruction</li>
</ul>
In this section we are going to evaluate also the project management


</bloquote>

</details>

---

<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 4.5 points)</strong>
</summary>

<bloquote>
You can get a maximum of 4.5 points after completing the Analysis and Reflection section.
</bloquote>

</details>

---

# Analysis and reflection

## Future Work

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Explain how you would improve your RESTful API and your client application. Try to develop the ideas, and explain why each improvement is needed

</bloquote>

</details>


---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Evaluation criteria(max 1.5 points)</strong>
</summary>

<bloquote>
<ul>
	<li>Future work is provided and carefully thought out: <strong>1.5</strong></li>
</ul>
</bloquote>

</details>

---

Although the API implemented during this course fulfills its purpose, some improvement suggestions came up during our work. For instance, a fully implemented user management could provide additional value for all users of the API. In the current state, the user management capabilities of the API are based on secret tokens that are used to access and modify information. Usability-( and security-)wise, one improvement could be to change token management by allowing users to decide their own tokens and store only their hashes in the database.

Second security improvement could be to improve the handling of requests targeting resources that require authentication (use of secret keys). Although this was taken into account with some resources, some endpoints can still be used to enumerate information about platform's users or events (if user tries to delete event, the API first tells does the event exist and only after that it checks the authentication token).

At its current state, if some information about event or user is not given, an empty string is stored as object's value in the database. API accepts requests that lack the information, but this could be one subject for future improvements.

For client, there is a lot to improve. At its current state it is just a barebone program that can be used to demonstrate most of the API's capabilities (which in our opinion should fit perfectly within the scope of this course). Although most command line users might feel themselves cosy with our client's raw and unfinished-like CLI, a well designed GUI would definitely lure also non-technical users to test it. Usability-wise a client should also have the ability to export and import events from other platforms (e.g. Google Calendar).



## Lessons learnt

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Discuss in this section the things that you would have done differently if you started the project after this course ends.

</bloquote>

</details>


---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Evaluation criteria(max 1.0 points)</strong>
</summary>

<bloquote>
<ul>
	<li>A short reflective description of what was learned while working on the project <strong>1.0</strong></li>
</ul>
</bloquote>

</details>

---

If we were to start the project from the beginning now, we would probably spend a lot less time on planning the initial API sketch. The process seems to be very terative so it is more useful to do these both hand in hand. As can be seen when comapring our first designs to what actually got implemented, we could have avoided some shortcomings with our current knowledge of the technical requirements.



## Comments about the project

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Comment where you encountered the main difficulties while doing your project work. Discuss about the easiest/most difficult parts of the project. Provide convincing statements.

</bloquote>

</details>


---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Evaluation criteria(max 1.0 points)</strong>
</summary>

<bloquote>
<ul>
	<li>A short reflective description of the easiest/most difficults parts of the projects <strong>1.0</strong></li>
</ul>
</bloquote>

</details>

---


The most difficult parts were the design process of the API and getting in to the mindset of actually designing and documenting before starting the implementation phase. Afterwards this seemed to be however the better way to complete the project. During the design phase we didn't consider some technical aspects were not considered, and some changes had to be made during the implementation phase. Although this at the time seemed somewhat frustrating, it helped us to gain better understanding of the project's technical requirements. Implementation itself was relatively easy and fun thanks to helpful exercises and a great project team.


## Comments about the course

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Make sincere comments about the course. How this course could be improved? What should be changed? What should not be changed?


</bloquote>

</details>

---

<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Evaluation criteria(max 1.0 points)</strong>
</summary>

<bloquote>
<ul>
	<li>Useful course feedback - what we should change, what we should keep: <strong>1.0</strong></li>
</ul>
</bloquote>

</details>

---

Otherwise great and interesting course, but some of the course materials were confusing because of wrong dates and links.


## Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|Analysing our project|Eetu|1| 
|Analysing our project|Joel|1| 
|Analysing our project|Lauri|1| 