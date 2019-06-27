authentication-service:

1.Reviewer Login:
        
         reviewer:
             {
		emailId:String
		password:String
		role:String
	     }

2.ProductOwner Login:

	productOwner:
             {
		emailId:String
		password:String
		role:String
	     }


Registration Service:


1.Reviewer Registration:

	   reviewer:
		{
			name:String
			emailId:String
			role:String
			password:String
			confirmPassword:String
			img:byte[]

	                   reviewer profile service: [
							{
							productName:String
							image:byte[]
							title:String
							reviewDescription:String
							productQuality:int
							valueForMoney:int
							userFriendly:int
							}
						   ]
		}


2.Product Owner 

	productOwner:
		{
			name:String
			emailId:String
			role:String
			password:String
			confirmPassword:String
			img:byte[]

	                   productOwner profile service: [
								{
								productName:String
								image:byte[]
								model:String
								category:String
								subCategory:String
								price:BigDecimal
								description:String
								}
						         ]
		}




1.Product Services:
	{
		productName:String								
		image:byte[]
		model:String
		category:String
		subCategory:String
		price:bigdecimal
		description:String							          															
	}	


1.Review Services:
         {
		productName:String
		image:byte[]
		title:String
		reviewDescription:String
		productQuality:int
		valueForMOney:int
		userFriendly:int
	}						
									



Recommendation Service:




NLP Service:






    
