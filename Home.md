Welcome to the WalkingArt wiki!<br>
1.测试MVP模式<br>
2。代码如下：
ILoginModel.java<br>
public interface ILoginModel {
	<T>void getLoginBackBean(RxAppCompatActivity mContext, LoginRequestBean mLoginRequestBean, OnMVPHttpTaskListener<T> mvpHttpTaskListener);
}<br>
实现imodel<br>
public class LoginModel implements ILoginModel {

    @Override
    public <T>void getLoginBackBean(RxAppCompatActivity mContext,LoginRequestBean mLoginRequestBean,
                                 final OnMVPHttpTaskListener<T> mvpHttpTaskListener) {
        // TODO Auto-generated method stub


        LoginApi mLoginApi = new LoginApi(mContext,mLoginRequestBean, new OnHttpTaskListener<T>() {
            @Override
            public void onPreTask() {
                mvpHttpTaskListener.onPreTask();
            }

            @Override
            public void onTaskError(Throwable throwable) {
                mvpHttpTaskListener.onTaskError(throwable);
            }

            @Override
            public void onSuccessTask(T bean) {
                mvpHttpTaskListener.onSuccessTask(bean);
            }

            @Override
            public void onFinishTask() {
                mvpHttpTaskListener.onFinishTask();
            }

            @Override
            public void onCancel() {
                mvpHttpTaskListener.onCancel();
            }
        });

        HttpManager.doHttpDeal(mLoginApi);


    }


}
<br>编写presenter<br>
public class LoginPresenter {
	public ILoginView mILoginView;
	public ILoginModel mILoginModel;

	public LoginPresenter(ILoginView View){
		this.mILoginView = View;
		mILoginModel = new LoginModel();
	}
	
	public void getLoginBackBean(RxAppCompatActivity mContext, LoginRequestBean mLoginRequestBean){

		mILoginModel.getLoginBackBean(mContext,mLoginRequestBean,new OnMVPHttpTaskListener<LoginBackBean>() {

			@Override
			public void onPreTask() {
				// TODO Auto-generated method stub
				mILoginView.LoginPrepare();
			}

			@Override
			public void onTaskError(Throwable throwable) {
				// TODO Auto-generated method stub
				mILoginView.LoginError(throwable);
			}

			@Override
			public void onSuccessTask(LoginBackBean bean) {
				// TODO Auto-generated method stub
				mILoginView.LoginSucess(bean);
			}

			@Override
			public void onFinishTask() {
				// TODO Auto-generated method stub
				mILoginView.Loginfinish();
			}

			@Override
			public void onCancel() {
				// TODO Auto-generated method stub
			}
		});
	}
	
}
<br>最后在login.activity中调用<br>
//登录
		LoginRequestBean mLoginRequestBean = new LoginRequestBean();<br>
		mLoginRequestBean.setmUesrName("18612596132");<br>
		mLoginRequestBean.setmPassWord("111111");<br>
		mLoginRequestBean.setmPosCode("03610001");<br>
		LoginPresenter mLoginPresenter = new LoginPresenter(this);<br>
		mLoginPresenter.getLoginBackBean(this,mLoginRequestBean);<br><br>
@Override
	public void LoginSucess(LoginBackBean bean) {
		Log.e("LoginSuccess = ", bean.toString());
	}

	@Override
	public void LoginError(Throwable ex) {
		Log.e("LoginError = ", ex.toString());
	}

	@Override
	public void LoginPrepare() {

	}

	@Override
	public void Loginfinish() {

	}