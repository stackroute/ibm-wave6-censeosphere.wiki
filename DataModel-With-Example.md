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
		                                        category:"electronic devices"
		                                        subCategory:"mobiles"
		                                        productName:"Redmi Note6"
		                                        productFamily:"Redmi"
		                                        image:byte[]
		                                        price:31000
		                                        rating:3.5
		                                        specification:"15MP back and 8MP front,6GB RAM and 64GB ROM"
		                                        description:"Support pubg game"
		                                        uploaded_on:2018-12-15 20:15:56
						   }


			                   ]
		}




product-search-services:

        {
		category:"electronic devices"
		subCategory:"mobiles"
		productName:"Redmi Note6"
		productFamily:"Redmi"
		image:byte[]
		price:31000
		rating:3.5
		specification:"15MP back and 8MP front,6GB RAM and 64GB ROM"
		description:"Support pubg game"
		uploaded_on:2018-12-15 20:15:56
      
        }
	


review-services:

         {
	         productName:"Redmi Note6"
	         image:byte[]
	         price:31000
	         title:"Good product"
	         reviewDescription:"I bought for my friend,camera is too good"
	         reviewed_on:2019-06-10 12:56:10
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
         rating:float
     }



