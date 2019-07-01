authentication-service:

           {
               emailId:String
               password:"String"
               role:"String"
           }



reviewer-profile-service:

	   reviewer:
		{
			name:String
                        reviewer_image:byte[]
                        credit_points:int

	                   reviewsGiven: [
						{
						    productName:String
						    review_image:byte[]  
                                                    rating:float
						    price:BigDecimal
						    review_title:String
						    Description:String
                                                    updated_on:Timestamp
                                                    

						},


						{
						    productName:String
						    review_image:byte[]  
                                                    rating:float
						    price:BigDecimal
						    review_title:String
						    Description:String
                                                    updated_on:Timestamp

						}

				         ]
		}




productowner-profile-service:

	productOwner:
		{
			name:String
		        productowner_img:byte[]

	                   productsUploaded [
						   {
							category:String
							subCategory:String
                                                        productName:String
                                                        productFamily:String
							image:byte[]
							price:BigDecimal
                                                        specification:String
							description:String
                                                        added_on:Timestamp  

						   },


						   {
							category:String
							subCategory:String
                                                        productName:String
                                                        productFamily:String
							image:byte[]
							price:BigDecimal
                                                        specification:String
							description:String
                                                        added_on:Timestamp
						   }


			                   ]
		}




productAddition-services:

	{
             productName:String
	     category:String
	     subCategory:String
             image:byte[]
	     productFamily:String
	     price:BigDecimal
             specifications:String
	     description:String
             added_on:Timestamp
      
        }
	


review-services:

         {
	      productName:String
	      image:byte[]
   	      rating:float
	      price:BigDecimal
	      title:String
	      reviewDescription:String
              updated_on:Timestamp
	 }
						
									


Recommendation Service:

         {
              productFamily:String
              subCategory:String  
              productName:String
              image:byte[]
	      price:BigDecimal
              rating:String
         }



NLP Service:

     {
         rating:float
     }



