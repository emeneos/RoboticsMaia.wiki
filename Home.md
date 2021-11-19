Welcome to the RoboticsMaia wiki!


# CODE FOR START STOP

begin
  userPage() 
  cls() 
  putln("Inici del prog ama") 
  
  //go to home
  //go to closerNeedle1 point (we do not go straight to needle1, just around the area)
  //go to needle1 point
  
  
  //go and pick needle
  //move to closerArmPoint
  //go to armpoint (this will touch the skin with the tip of the needle)
  movel(apppro(armPoint[0]),eina0[0],mNomSpeed) 
  //injet: move Xmm at Y speed  - wait  5  seconds until liquid empty. Message: injecting
  movel(apppro(armPoint[0],[0,0,-50,0,0,0]),eina0[0],mNomSpeed)
  //eject: going back to armpoint
  movel(apppro(armPoint[0]),eina0[0],mNomSpeed) 
  //move back to closerArmPoint
  //move to closerTrashPoin
  //go to trashPoint
  //open griper
  //go to closerHome
  //Go to Home
  
  //go and pick needle
  

  //TO DO : DEFINE MORE SPEEDS
  mNomSpeed.vel=30 
  movel(posicio2[0],eina0[0],mNomSpeed) 
  close(eina0[0]) 
  putln("Posicio 2a assolida. Element terminal tancat.") 
  open(eina0) 
  movej(posicio2[1],eina0[1],mNomSpeed) 
  close(eina0[1]) 
  putln("Posicio 2b assclida. Element terminal tancat.") 
end


begin
  popUpMsg("Pending movement commands have been canceled")
  resetMotion()
end