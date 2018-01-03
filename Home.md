# How to use this library

This page explains how to use Tokenizer library.

## 1. Copy files

- Copy [Hikipuro/Text](Hikipuro/Text) to your project folder.

## 2. Create your Tokenizer class

```cs
using Hikipuro.Text.Tokenizer;

class SomethingTokenizer {
}
```

## 3. Add TokenType to your Tokenizer class

```cs
using Hikipuro.Text.Tokenizer;

class SomethingTokenizer {
	public enum TokenType {
		Comma,
		Number,
		String,
		NewLine
	}
}
```

## 4. Create Tokenize method

```cs
using Hikipuro.Text.Tokenizer;

class SomethingTokenizer {
	public enum TokenType {
		Comma,
		Number,
		String,
		NewLine
	}

	public static TokenList<TokenType> Tokenize(string text) {
		// prepare Tokenizer object
		Tokenizer<TokenType> tokenizer = new Tokenizer<TokenType>();

		// prepare token patterns
		tokenizer.AddPattern(TokenType.Comma, "\\G,");
		tokenizer.AddPattern(TokenType.Number, @"\G\d+[.]?\d*");
		tokenizer.AddPattern(TokenType.String, @"\G""((?<=\\)""|[^\r\n""])*""");
		tokenizer.AddPattern(TokenType.NewLine, "\\G\r\n|\r|\n");

		// this event will be dispatched when the token will add to list
		// - e.Cancel = true;
		//   this is specify that don't add to list
		tokenizer.BeforeAddToken += (object sender, BeforeAddTokenEventArgs<TokenType> e) => {
			/*
			if (e.TokenMatch.Type == TokenType.NewLine) {
				e.Cancel = true;
				return;
			}
			//*/

			// type matching (string)
			if (e.TokenMatch.Type == TokenType.String) {
				/*
				// for debugging
				Console.WriteLine(
					"token: {0} ({1},{2}): {3}: {4}",
					e.TokenMatch.Index,
					e.TokenMatch.LineNumber, e.TokenMatch.LineIndex,
					e.TokenMatch.Type, e.TokenMatch.Text
				);
				//*/
				// trim double quotes
				string matchText = e.TokenMatch.Text;
				matchText = matchText.Trim('"');
				e.TokenMatch.Text = matchText;
			}
		};

		// this event will be dispatched when the token was added to list
		tokenizer.TokenAdded += (object sender, TokenAddedEventArgs<TokenType> e) => {
			/*
			// for debugging
			Console.WriteLine(
				"token: {0} ({1},{2}): {3}: {4}",
				e.Token.Index,
				e.Token.LineNumber, e.Token.LineIndex,
				e.Token.Type, e.Token.Text
			);
			//*/
		};

		// Tokenize
		TokenList<TokenType> tokens = tokenizer.Tokenize(text);

		// add EOF to last of list, if you want to have list guard
		/*
		Token<TokenType> tokenEOF = new Token<TokenType>();
		tokenEOF.Type = TokenType.EOF;
		tokens.Add(tokenEOF);
		//*/

		/*
		// show tokenized items (for debugging)
		foreach (Token<TokenType> token in tokens) {
			Console.WriteLine(
				"token: ({0},{1}): {2}: {3}",
				token.LineNumber, token.LineIndex,
				token.Type, token.Text
			);
		}
		//*/
		return tokens;
	}
}
```

## 5. Call your Tokenizer

```cs
string text = "to,tokenize,text";
TokenList<SomethingTokenizer.TokenType> tokens = SomethingTokenizer.Tokenize(text);

foreach (Token<SomethingTokenizer.TokenType> token in tokens) {
	if (token.Type == SomethingTokenizer.TokenType.NewLine) {
		// found new line
		continue;
	}
	if (token.Type == SomethingTokenizer.TokenType.Comma) {
		// found comma
		continue;
	}
	// found other string
}
```

done!
