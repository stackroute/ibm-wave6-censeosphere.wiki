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
							rating:float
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
							rating:float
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
							rating:float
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
							rating:float
							specification:String
							description:String
							uploaded_on:Timestamp
						   }


			                   ]
		}




product-search-services:

        {
		category:String
		subCategory:String
		productName:String
		productFamily:String
		image:byte[]
		price:BigDecimal
		rating:float
		specification:String
		description:String
		uploaded_on:Timestamp 

                          review-services: [
                                                  {
	                                              reviewed_by:String
	                                              reviewer_image:byte[]
	                                              review_title:String
	                                              reviewDescription:String
	                                              reviewed_on:Timestamp
                                                  },

                                                  {
	                                              reviewed_by:String
	                                              reviewer_image:byte[]
	                                              review_title:String
	                                              reviewDescription:String
	                                              reviewed_on:Timestamp
                                                  }
                                           ]    
      
        }
	


review-services:

         {
	         reviewed_by:String
	         productName:String
	         image:byte[]
	         price:BigDecimal
	         review_title:String
	         reviewDescription:String
	         reviewed_on:Timestamp
         }



Recommendation Service:

         {
              productFamily:String
              subCategory:String  
              productName:String
              image:byte[]
              price:BigDecimal
              rating:float
         }



NLP Service:

     {
         productName:String
         rating:float
     }



