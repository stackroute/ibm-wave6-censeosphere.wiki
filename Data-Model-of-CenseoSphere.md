user-authentication-service:

             {
		emailId:String
		password:String
		role:String
	     }



reviewer-profile-service:

	   reviewer:
		{
			name:String
			emailId:String
			role:String
			password:String
			confirmPassword:String
			img:byte[]

	                   reviewsGiven: [
						{
						    productName:String
						    image:byte[]  
                                                    rating:float
						    price:BigDecimal
						    title:String
						    reviewDescription:String
						},


						{
						    productName:String
						    image:byte[]
 						    rating:float
						    price:BigDecimal
						    title:String
						    reviewDescription:String
						}

				         ]
		}




productowner-profile-service:

	productOwner:
		{
			name:String
			emailId:String
			role:String
			password:String
			confirmPassword:String
			img:byte[]

	                   productsUploaded [
						   {
							productName:String
							category:String
							subCategory:String
							image:byte[]
							model:String
							price:BigDecimal
							description:String
						   },


						   {
							productName:String
							category:String
							subCategory:String
							image:byte[]
							model:String
							price:BigDecimal
							description:String
						   }


			                   ]
		}




product-services:

	{
             productName:String
	     category:String
	     subCategory:String
             image:byte[]
	     model:String
	     price:BigDecimal
	     description:String
        }
	


review-services:

         {
	      productName:String
	      image:byte[]
   	      rating:float
	      price:BigDecimal
	      title:String
	      reviewDescription:String
	 }
						
									


Recommendation Service:




NLP Service:




