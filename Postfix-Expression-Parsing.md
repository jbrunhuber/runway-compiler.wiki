# Postfix Expression Parsing #

### How I parse postfix-expressions ###

## Postfix Tree ##

The following example:
`
cat[1337].getMeowCnt()--;
`

Will be represented as:


![postfix tree diagram](https://bitbucket-assetroot.s3.amazonaws.com/repository/54gnn6/2443576235-Unbenanntes%20Diagramm.png?Signature=RXOBaVL2lsfk27BPgEzHxxMcTwg%3D&Expires=1447318002&AWSAccessKeyId=0EMWEFSGA12Z1HF1TZ82)

## Implementation in runway ##

At first I declare two pointers. The first one is an expression because we'll set the primary expression *(explained later)* at the beginning. During the iteration the last_tmp_expr is always the expression from the last iteration cycle or the primary expression at the beginning.
The current_postfix_expr is the current handled expression during the iteration.

`
Expression *last_tmp_expr = 0;
PostFixExpression *current_postfix_expr = 0;
`

Then we parse the primary expression. In every postfix expression we have a primary expression at the left-hand side. Let's give you an example:

`
functionToCall();
`
 is now our primary expression. The brackets next the the function-identifier is a FunctionCallPostfixExpression. The primary expression *(functionToCall)* will be set as the lhs on the FunctionCallPostfixExpression.

`
unicorn.unicornMagicCount;
`
In this example the unicorn is our primary expression. Then we have a field access postfix expression. In this node I  use a std::string for the field identifier. The unicorn primary expression *(identifier)* will be parsed before the iteration while the field access expression will be parsed during the iteration.
`
Expression* primary_expr = 0;
parsePrimaryExpression(&primary_expr);
last_tmp_expr = primary_expr;
`

So let's start to parse the rest using an infinite for loop. We can't do that recursively because postfix-expression are left-recursive so we can't build the tree.


`for(;;) {
	if (_current_token.textual_content == ".") {
		//field access
		nextToken(); //step '.'
		FieldAccessPostFixExpression *field_access_expr = new FieldAccessPostFixExpression;
		field_access_expr->identifier = _current_token.textual_content;
		nextToken(); //step identifier
		current_postfix_expr = field_access_expr;
	} else if (_current_token.textual_content == "[") {
		//array
		ArrayPostFixExpression *array_postfix_expr = new ArrayPostFixExpression;
		nextToken(); //step '['
		Expression *array_index_expr = 0;
		parseExpression(&array_index_expr);
		array_postfix_expr->index = array_index_expr;
		nextToken(); //step ']'
		current_postfix_expr = array_postfix_expr;
} ...`
Now we iterate through the loop as long as no postfix symbols can be found. I determine which postfix-expression our token is and create a node for the right element so I don't have to cast the postfix-expression to its subtypes. At the end I set the current_postfix_expr to our postfix expression.


`current_postfix_expr->lhs_postfix_expr = last_tmp_expr;
last_tmp_expr = current_postfix_expr;`


At last I set the last_tmp_expr as left-hand side in our current_postix_expr *(left recursion here)*.
Then the current expression becomes the last expression of the next iteration.