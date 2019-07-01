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

	                   reviewsGiven: [
						{
						    productName:String
						    review_image:byte[]  
                                                    rating:float
						    price:BigDecimal
						    review_title:String
						    Description:String

						},


						{
						    productName:String
						    review_image:byte[]  
                                                    rating:float
						    price:BigDecimal
						    review_title:String
						    Description:String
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
						   }


			                   ]
		}




Addproduct-services:

	{
             productName:String
	     category:String
	     subCategory:String
             image:byte[]
	     productFamily:String
	     price:BigDecimal
             specifications:String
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
{
             
              productName:String
              image:byte[]
	      price:BigDecimal
              rating:String
            
             
 
}



NLP Service:
  {
    rating:float
  }



