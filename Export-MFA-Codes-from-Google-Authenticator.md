## Warning

Let me start with a warning. Be **very suspicious** of any website and/or application that allows you to decode your MFA QR codes. 

You don't want to make your MFA code available to anyone. 

Follow the described process only if you understand what you are doing and the consequences of your actions.

IN NO EVENT SHALL THE AUTHOR OF THIS TEXT AND SOFTWARE BE LIABLE FOR ANY DIRECT, INDIRECT, INCIDENTAL, SPECIAL, EXEMPLARY, OR CONSEQUENTIAL DAMAGES (INCLUDING, BUT NOT LIMITED TO, PROCUREMENT OF SUBSTITUTE GOODS OR SERVICES; LOSS OF USE, DATA, OR PROFITS; OR BUSINESS INTERRUPTION) HOWEVER CAUSED AND ON ANY THEORY OF LIABILITY, WHETHER IN CONTRACT, STRICT LIABILITY, OR TORT (INCLUDING NEGLIGENCE OR OTHERWISE) ARISING IN ANY WAY OUT OF THE USE OF THIS SOFTWARE, EVEN IF ADVISED OF THE POSSIBILITY OF SUCH 

Now that we've got this out of the way, we can continue.

## Exporting MFAs from Google Authenticator

Open the Google Authenticator app on your phone, open the menu and tap "Transfer Accounts", then select the accounts you want to export and tap the "Export" button. You will be presented with a QR Code.

![image](https://github.com/uaraven/otpauth-ciq/assets/278908/74a89028-a0d8-416a-91cb-7851e4cbbe2e) 
![image](https://github.com/uaraven/otpauth-ciq/assets/278908/2541b892-7c3f-45eb-afb1-8ad05a2c3bfe) 
![image](https://github.com/uaraven/otpauth-ciq/assets/278908/e8ee9217-97d8-4e31-8dba-23903a74aa3d)

Make a screenshot of the QR code and save it.

## Extracting MFA secrets from the QR code

Open https://d184xau49wdnob.cloudfront.net/ in your browser. Read carefully through the warning. If you don't feel like sharing your MFA codes with this website, don't proceed. Better be safe than sorry.

Accept the warning. Now click on the "Upload QR Code image" button, select the screenshot you saved in the previous step and upload it.

You should see the list of the MFA accounts that you've exported from the Google Authenticator on the right.

![image](https://github.com/uaraven/otpauth-ciq/assets/278908/05683f84-834e-4d4a-8772-bd815632eb06)

Copy the Secret codes and use them in the 2FA Codes.



