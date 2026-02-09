 TGA Manipulation Project                                                                                                          
                                                                                                                                    
  Project Description                                                                                                               
                                                                                                                                    
  A command-line image processing tool built in C++ for manipulating TGA (Truevision Graphics Adapter) image files. The application 
  supports various image blending modes and color channel operations, allowing users to apply filters, combine images, and transform
   pixel data.                                                                                                                      
                                                                                                                                    
  Supported Operations:                                                                                                             
  - Multiply - Blend two images using multiplication                                                                                
  - Subtract - Subtract one image from another                                                                                      
  - Overlay - Conditional blending (multiply/screen based on pixel values)                                                          
  - Screen - Lighten images using screen blend mode                                                                                 
  - Combine - Merge three grayscale images into RGB channels                                                                        
  - Flip - Reverse the image vertically                                                                                             
                                                                                                                                    
  Color Channel Operations:                                                                                                         
  - Extract individual color channels (red, green, blue)                                                                            
  - Add color values to specific channels                                                                                           
  - Scale color channel intensity                                                                                                   
                                                                                                                                    
  Screenshots                                                                                                                       
                                                                                                                                    
  Coming soon                                                                                                                       
                                                                                                                                    
  How to Run It                                                                                                                     
                                                                                                                                    
  Prerequisites                                                                                                                     
                                                                                                                                    
  - C++ compiler with C++11 support (g++ recommended)                                                                               
  - Make                                                                                                                            
                                                                                                                                    
  Build                                                                                                                             
                                                                                                                                    
  make                                                                                                                              
                                                                                                                                    
  Or compile manually:                                                                                                              
  g++ -o project2.out -Isrc -std=c++11 src/*.cpp                                                                                    
                                                                                                                                    
  Usage                                                                                                                             
                                                                                                                                    
  ./project2.out [output_file] [input_file] [operation] [additional_input_if_needed]                                                
                                                                                                                                    
  Note: You must provide your own TGA image files.                                                                                  
                                                                                                                                    
  Examples                                                                                                                          
                                                                                                                                    
  ./project2.out output/result.tga input/image.tga flip                                                                             
  ./project2.out output/blended.tga input/base.tga multiply input/layer.tga                                                         
  ./project2.out output/diff.tga input/image1.tga subtract input/image2.tga                                                         
                                                                                                                                    
  Technologies Used                                                                                                                 
                                                                                                                                    
  - C++                                                                                                                             
  - C++11 Standard                                                                                                                  
  - Make                                                                                                                            
                                                                                                                                    
  What I Learned                                                                                                                    
                                                                                                                                    
  - Binary File I/O - Reading and writing binary file formats, handling raw byte data                                               
  - Image Processing Algorithms - Implementing blend modes (multiply, screen, overlay) and understanding how pixel manipulation     
  works mathematically                                                                                                              
  - Command-Line Argument Parsing - Building a flexible CLI that chains multiple operations                                         
  - Working with Pixel Data - Manipulating RGB color channels and understanding image data structures                               
                                                                                                                                    
  Challenges Overcome                                                                                                               
                                                                                                                                    
  Parsing the TGA header metadata alongside the actual image data led to a frustrating bug where the pixel data was read one index  
  offset from its intended location, causing each rendered image to appear shifted by one pixel. Debugging this required careful    
  analysis of the binary file structure and byte alignment. 
