# User story

## Description

As a user, I want to generate a Testlet for a software of assessments for answered by candidates.
In the assessments industry, items are test questions to be answered by candidates. Items can be pretest or operational. Pretest items don’t count towards a candidate’s score.
Candidates are given a set of items they need to answer. This set is called a Testlet.
A sample Testlet with 5 items (pictured below)–

 
![image](https://user-images.githubusercontent.com/103961906/166622991-bb7185df-d45a-40d1-8af8-70b46e76933c.png)


# Acceptance Criteria

•	There is a Testlet with a fixed set of 10 items. 6 of the items are operational and 4 of them are pretest items.
•	The requirement is that the _order_ of these items should be randomized such that –
o	The first 2 items are always pretest items selected randomly from the 4 pretest items.
o	The next 8 items are mix of pretest and operational items ordered randomly from the remaining 8 items.

# Unit test

1.	Validate null parameters
1.1.	Test when the testletId parameter contains a null value.
1.2.	Test when the items parameter contains a null value.

2.	Validate that the Testlet contains 10 elements
2.1.	Test behavior when the Testlet does not contain 6 elements of operational type.
2.2.	Test behavior when the Testlet does not contain 4 elements of pretest type.

3.	Validate that the Testlet in the Randomize function is executed correctly
3.1.	Validate that the first ones are always of the pretest type.
3.2.	Validate that the remaining Items are ordered randomly.

# Unit test development

1.	Validate null parameters
1.1.	Test when the testletId parameter contains a null value.
  
![image](https://user-images.githubusercontent.com/103961906/166623031-49f1f6f2-2319-4e13-82d5-cd570f0d549d.png)
![image](https://user-images.githubusercontent.com/103961906/166623052-e810a79c-78f0-4235-adcb-3ef2fbb69d67.png)

1.2.	Test when the items parameter contains a null value.
![image](https://user-images.githubusercontent.com/103961906/166623069-329bbb7d-ed78-4a6f-affc-2a1c04586004.png)
![image](https://user-images.githubusercontent.com/103961906/166623080-b2d2f0d3-691d-46a1-95d1-943e49f1cc8b.png)
  

2.	Validate that the Testlet contains 10 elements
2.1.	Test behavior when the Testlet does not contain 6 elements of operational type.
![image](https://user-images.githubusercontent.com/103961906/166623113-14dc4f06-c72a-41bf-bb1a-76b0869007ed.png)
![image](https://user-images.githubusercontent.com/103961906/166623125-75290e79-344a-40c3-aff7-87885f56502c.png)
  
2.2.	Test behavior when the Testlet does not contain 4 elements of pretest type.
![image](https://user-images.githubusercontent.com/103961906/166623138-9a673bdb-9d55-47e7-83f9-ecb7f6310f1f.png)
![image](https://user-images.githubusercontent.com/103961906/166623148-3849e417-8cc4-46da-9f74-d33c4d380013.png)
  

3.	Validate that the Testlet in the Randomize function is executed correctly
3.1.	Validate that the first ones are always of the pretest type.
![image](https://user-images.githubusercontent.com/103961906/166623160-33c53604-5d10-4067-bc0a-56b416eda569.png)
![image](https://user-images.githubusercontent.com/103961906/166623168-0c391471-8c67-440e-9971-621e8808777b.png)
  
3.2.	Validate that the remaining Items are ordered randomly.
![image](https://user-images.githubusercontent.com/103961906/166623181-281d7dd0-4d8d-4d2b-9b58-f7b47a2fc7c4.png)
![image](https://user-images.githubusercontent.com/103961906/166623193-8b8a1def-6eaf-4da1-8b99-e4b0d0dd372a.png)
  


# Refactor

# Run all tests again



