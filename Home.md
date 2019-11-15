``Welcome to the PalindromeProblem wiki!
# Palindrome Problem
The repository is created for purposes of show simplicity of linq method.
This method will be demonstrated in application of solving classic programming palindrome problem.
As for the problem in details, it answers the question whether string is palindrome. Accoding to https://en.wikipedia.org/wiki/Palindrome palinrome is a word, number, phrase, or other sequence of characters which reads the same backward as forward
Palindrome samples: "abbba", "Nan", "SaaS"
But there more complex samples: "mam is not'ton! Si Mam?"

The algorithm for this problem compares the first left (if exists) significant letter with the first right (if exists) significant letter, then the second left significant letter with the second right significant letter, and so on before "left" and "right" doesn't reach the "middle".

The decision is work with moving of leftIndex and rightIndex in "while"-loop with "while"-loops inside to find next significant letters. 
You can see code of this implementation in extension method IsPalindrome(this string input)
```c#
public static bool IsPalindrome(this string input)
{
	var letterCount = input.Count(x => x.IsLetter());
	if (letterCount == 0 || letterCount == 1) return true;
	var leftIndex = 0;
	var rightIndex = input.Count() - 1;

	while (leftIndex <= rightIndex)
	{
		while (leftIndex < input.Count() && !input[leftIndex].IsLetter())
		{
			leftIndex++;
		}
		while (rightIndex > InvalidIndex && !input[rightIndex].IsLetter())
		{
			rightIndex--;
		}
		if (leftIndex != input.Count() && rightIndex != InvalidIndex)
		{
			if (input[rightIndex].ToLower() != input[leftIndex].ToLower())
			{
				return false;
			}
		}
		leftIndex++;
		rightIndex--;
	}
	return true;
}    
```
It has O(n) time comlexity and O(1) memory usage. What may be better? So that is pretty optimized. But in some case it makes useless work. This decision has taken about forty minutes. I think it's too long time to code for this simple problem. There are too many pitfalls.
Let's start with enumerating drawbacks of this low level, procedure-style implementation.
Firstly, there is index handling. It's dangerous and very dangerous, becouse of IndexOutOfRangeException. So it was my first mistake.
Then, while-loop inside while-loop! What may more complicated and adjacent to "infinity". You must be very attentive to condition of loops endings. And this was second mistake.
The next disadvantage is several places of index changing. The last one has been skipped by me. And so it was third error.
I will glad to see more safe and simple low level, index-based implementation.

But after some speculations about these drawbacks I can suggest the same algorithm with high level, declarative implementaion. So no index, no while. Enumerable and LINQ will help us.
```c#
public static bool IsPalindromeSimple(this string input)
{
    var halfLetterCount = input.Count(x => x.IsLetter()) / 2;

    var leftHalfChars = input
        .Where(ch => ch.IsLetter())
        .Take(halfLetterCount);

    var rightHalfChars = input
        .Where(ch => ch.IsLetter())
        .Reverse()
        .Take(halfLetterCount);

    return leftHalfChars
        .Zip(rightHalfChars, (left, right) => left.ToLower() == right.ToLower())
        .All(x => x);
}
```
It has same perfomance properties that previous one, but there are no complicated, unsafe places. And in my opinion it's logically clear.




