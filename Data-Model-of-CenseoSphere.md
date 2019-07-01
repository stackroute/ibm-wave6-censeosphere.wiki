authentication-service:

           {
               emailId:String
               password:String
               role:String
           }



reviewer-profile-service:

	   reviewer:
		{
                      name:String
                      reviewer_image:byte[]
                      credit_points:int
		
	                   reviewsGiven: [
						   {
							category:String
							subCategory:String
							productName:String
							productFamily:String
							image:byte[]
							price:BigDecimal
							specification:String
							description:String
							uploaded_on:Timestamp
							review_title:String
							review_description:String
							reviewed_on:Timestamp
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
							uploaded_on:Timestamp
							review_title:String
							review_description:String
							reviewed_on:Timestamp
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
							uploaded_on:Timestamp  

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
							uploaded_on:Timestamp
						   }


			                   ]
		}




productAddition-services:

        {
		category:String
		subCategory:String
		productName:String
		productFamily:String
		image:byte[]
		price:BigDecimal
		specification:String
		description:String
		uploaded_on:Timestamp 
      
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




productSearch-service:

        {
		category:String
		subCategory:String
		productName:String
		productFamily:String
		image:byte[]
		price:BigDecimal
		specification:String
		description:String
		uploaded_on:Timestamp 
      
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



